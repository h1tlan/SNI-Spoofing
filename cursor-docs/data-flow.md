# Data Flow

This document traces data through the system from the moment a local application connects, through the DPI bypass injection phase, to the bidirectional relay phase.

---

## Phase 1 — Startup

```
python main.py
│
├─ Load config.json
│   → LISTEN_HOST, LISTEN_PORT, CONNECT_IP, CONNECT_PORT, FAKE_SNI
│
├─ get_default_interface_ipv4(CONNECT_IP)
│   → Opens a UDP socket, "connects" to CONNECT_IP:53 (no actual packet sent)
│   → OS selects the interface; getsockname() returns its IP
│   → Stored as INTERFACE_IPV4 (e.g., "192.168.1.5")
│
├─ Build WinDivert filter string:
│   "tcp and ((ip.SrcAddr == <INTERFACE_IPV4> and ip.DstAddr == <CONNECT_IP>)
│             or (ip.SrcAddr == <CONNECT_IP> and ip.DstAddr == <INTERFACE_IPV4>))"
│   → Only TCP between the local machine and the upstream server is intercepted
│
├─ Instantiate FakeTcpInjector(w_filter, fake_injective_connections)
│   → Opens WinDivert handle with the filter
│
├─ Start daemon thread: fake_tcp_injector.run()
│   → WinDivert recv loop begins (blocks waiting for matching packets)
│
└─ asyncio.run(main())
    → Create TCP server socket on LISTEN_HOST:LISTEN_PORT
    → Begin accept loop
```

---

## Phase 2 — Incoming Connection Accepted

```
Local app connects to 0.0.0.0:40443
│
└─ asyncio accept loop
    incoming_sock, addr = await loop.sock_accept(mother_sock)
    incoming_sock.setblocking(False)
    asyncio.create_task(handle(incoming_sock, addr))
```

---

## Phase 3 — handle() Sets Up the Outgoing Connection

```
handle(incoming_sock, incoming_remote_addr):
│
├─ Build fake_data:
│   ClientHelloMaker.get_client_hello_with(
│       rnd      = os.urandom(32),   ← random per connection
│       sess_id  = os.urandom(32),   ← random per connection
│       target_sni = FAKE_SNI,       ← from config.json
│       key_share  = os.urandom(32)  ← random per connection
│   )
│   → Returns 517 bytes of syntactically valid TLS 1.3 ClientHello
│
├─ Create outgoing_sock:
│   socket.AF_INET, SOCK_STREAM, non-blocking
│   bind to (INTERFACE_IPV4, 0)   ← OS picks ephemeral port
│   SO_KEEPALIVE, TCP_KEEPIDLE=11, TCP_KEEPINTVL=2, TCP_KEEPCNT=3
│
├─ src_port = outgoing_sock.getsockname()[1]   ← OS-assigned ephemeral port
│
├─ Create FakeInjectiveConnection:
│   id = (INTERFACE_IPV4, src_port, CONNECT_IP, CONNECT_PORT)
│   fake_data = <517-byte ClientHello>
│   bypass_method = "wrong_seq"
│   peer_sock = incoming_sock
│   monitor = True
│
├─ Register: fake_injective_connections[conn.id] = conn
│   → WinDivert thread can now find this connection by 4-tuple
│
└─ await loop.sock_connect(outgoing_sock, (CONNECT_IP, CONNECT_PORT))
    → OS sends SYN packet → intercepted by WinDivert thread (Phase 4)
```

---

## Phase 4 — TCP Three-Way Handshake (WinDivert Thread)

All packets between INTERFACE_IPV4 and CONNECT_IP are intercepted and routed through `FakeTcpInjector.inject()`.

```
Outbound SYN intercepted:
│   packet.is_outbound = True
│   c_id = (src_ip, src_port, dst_ip, dst_port)  ← matches registered connection
│   on_outbound_packet(packet, connection):
│     Validates: SYN=1, ACK=0, RST=0, FIN=0, payload=empty, ack_num=0
│     connection.syn_seq = packet.tcp.seq_num     ← record ISN
│     w.send(packet, False)                       ← forward normally
│
Inbound SYN-ACK intercepted:
│   packet.is_inbound = True
│   c_id = (dst_ip, dst_port, src_ip, src_port)  ← reversed 4-tuple for inbound
│   on_inbound_packet(packet, connection):
│     Validates: ACK=1, SYN=1, RST=0, FIN=0, payload=empty
│     Verifies: ack_num == (syn_seq + 1) & 0xffffffff
│     connection.syn_ack_seq = packet.tcp.seq_num ← record server's ISN
│     w.send(packet, False)                       ← forward normally
│
Outbound ACK intercepted (completes handshake):
│   on_outbound_packet(packet, connection):
│     Validates: ACK=1, SYN=0, RST=0, FIN=0, payload=empty
│     Verifies: seq == (syn_seq + 1) & 0xffffffff
│     Verifies: ack == (syn_ack_seq + 1) & 0xffffffff
│     w.send(packet, False)                       ← forward normally
│     connection.sch_fake_sent = True
│     threading.Thread(target=fake_send_thread, args=(packet, connection)).start()
```

---

## Phase 5 — Fake Packet Injection (fake_send_thread)

This runs in a short-lived daemon thread, 1ms after the ACK is forwarded:

```
fake_send_thread(packet, connection):
│
├─ time.sleep(0.001)   ← let the real ACK arrive at the server first
│
├─ with connection.thread_lock:
│     if not connection.monitor: return  ← connection may have been torn down
│
│     Mutate the captured ACK packet:
│       packet.tcp.psh = True
│       packet.ip.packet_len += len(connection.fake_data)   (517 bytes)
│       packet.tcp.payload = connection.fake_data
│       packet.ipv4.ident = (packet.ipv4.ident + 1) & 0xffff  ← bump IP ID
│
│     For wrong_seq:
│       packet.tcp.seq_num = (connection.syn_seq + 1 - 517) & 0xffffffff
│       ← This is BELOW the server's receive window (server expects syn_seq+1)
│       ← DPI reads it; real TCP stack discards it
│
│       connection.fake_sent = True
│       w.send(packet, True)   ← reinjection=True (new packet, not re-release)
```

---

## Phase 6 — Server Responds to the Fake Packet

The remote server's TCP stack receives the fake packet. Because the sequence number is out of window, the server likely:

- Discards the data silently, OR
- Sends a bare ACK (duplicate ACK) to inform the sender the data was out of window

Either way, an inbound ACK arrives back:

```
Inbound ACK intercepted:
│   on_inbound_packet(packet, connection):
│     Validates: ACK=1, SYN=0, RST=0, FIN=0, payload=empty
│     connection.fake_sent == True  ← required condition
│     Verifies seq == (syn_ack_seq + 1) & 0xffffffff
│     Verifies ack == (syn_seq + 1) & 0xffffffff
│
│     connection.monitor = False
│     connection.t2a_msg = "fake_data_ack_recv"
│     connection.running_loop.call_soon_threadsafe(connection.t2a_event.set)
│     ← Signal the asyncio event loop
│     (packet NOT forwarded — monitor drops it here)
```

---

## Phase 7 — Asyncio Receives Signal and Starts Relay

```
handle() (asyncio coroutine, was waiting):
│
│   await asyncio.wait_for(fake_injective_conn.t2a_event.wait(), 2)
│   ← Wakes up here
│
│   t2a_msg == "fake_data_ack_recv"  → success
│
│   fake_injective_conn.monitor = False
│   del fake_injective_connections[fake_injective_conn.id]
│   ← Deregistered: WinDivert no longer intercepts this connection's packets
│
│   oti_task = asyncio.create_task(
│       relay_main_loop(outgoing_sock, incoming_sock, current_task, b"")
│   )
│   await relay_main_loop(incoming_sock, outgoing_sock, oti_task, b"")
```

---

## Phase 8 — Bidirectional Relay

```
relay_main_loop(sock_1, sock_2, peer_task, first_prefix_data):
│   loop = asyncio.get_running_loop()
│   while True:
│       data = await loop.sock_recv(sock_1, 65575)
│       if not data: raise ValueError("eof")
│       if first_prefix_data:
│           data = first_prefix_data + data
│           first_prefix_data = b""
│       await loop.sock_sendall(sock_2, data)
│
│   On any exception:
│       sock_1.close()
│       sock_2.close()
│       peer_task.cancel()
│       return
```

Two mirror instances run concurrently:
- `incoming_sock → outgoing_sock` (local app → upstream server)
- `outgoing_sock → incoming_sock` (upstream server → local app)

When either direction encounters EOF or an error, both directions are torn down together.

---

## Error Paths

| Event | Action |
|-------|--------|
| `sock_connect` fails | `monitor=False`, deregister, close both sockets |
| `t2a_event` timeout (2s) | `monitor=False`, deregister, close both sockets |
| `t2a_msg == "unexpected_close"` | `monitor=False`, deregister, close both sockets |
| Unexpected packet in WinDivert | `on_unexpected_packet`: close sockets, set `unexpected_close`, reinject |
| Relay EOF / exception | Both relay tasks cancel each other, sockets closed |
