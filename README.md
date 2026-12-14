# Crazy Tank (Fortress2) — protocol captures & frame notes

黑盒逆向抓包记录：疯狂坦克 / Fortress2 私服客户端与服务端之间的真实报文。
Raw packet captures of the Crazy Tank (Fortress2) online protocol, taken from a
real client against a private server. Intended as ground truth for anyone
re-implementing the server side.

## 抓包环境 / Capture setup

| item | value |
|---|---|
| client | Windows 11, 192.168.1.2 |
| server | Windows XP, 192.168.1.32, `F2S1.EXE` |
| tool | Wireshark 4.6.10 + Npcap, `dumpcap` on the wired NIC |
| filter | `host 192.168.1.32 and tcp` (no port filter — the login port rotates) |

Ports observed: **41820** is the always-on game/room connection.
**41810** and **41812** alternate as the login/lobby connection between runs,
so a port filter will silently produce empty captures. Do not filter on 41810.

Note: Npcap sometimes records the same frame 2–3 times a few microseconds apart
(shown as retransmission / dup ACK). Deduplicate by `(tcp.stream, payload)`
before analysis. The `*-hex.txt` files are already deduplicated.

## 帧格式 / Frame format

Every application frame:

```
+--------+--------+------------------+
| len    | opcode | payload          |
| u16 BE | u16 BE | len - 2 bytes    |
+--------+--------+------------------+
```

`len` counts everything **after** the length field itself (opcode + payload).
Verified across all captures with no exceptions.

## 连接结构 / Connection layout

One game session uses two TCP connections:

1. login connection on 41810/41812 — handshake, login, lobby
2. game connection on 41820 — room and battle traffic

## Opcode 表 / Opcode table

C = client→server, S = server→client.

### 连接层 / connection layer (login port only)

| op | dir | meaning |
|---|---|---|
| `F006` / `F007` | C/S | platform-level connect handshake (57-byte reply) |
| `F200` / `F201` | C/S | platform-level keepalive |

### 登录与大厅 / login & lobby

| op | dir | meaning |
|---|---|---|
| `1006` / `1007` | C/S | game handshake, 21 bytes with a fixed constant block |
| `1106` / `1107` | C/S | login; reply carries account name + permission bytes |
| `1400` / `1401` | C/S | client build/version (`01f4` = 500) |
| `1112` | S | server status push |
| `2302` / `2303` | C/S | encrypted block A |
| `5104` / `5105` | C/S | session token exchange (8 bytes, differs per session) |
| `3000` / `3001` | C/S | enter lobby |
| `4020` / `4021` | C/S | room list |
| `3400` / `3401` | C/S | player info |
| `1090` | C | keepalive, every 60 s |

### 房间 / room

| op | dir | meaning |
|---|---|---|
| `4010` / `4011` | C/S | **create room** |
| `4012` / `4013` | C/S | **join existing room** |
| `3110` / `3111` | C/S | request room detail |
| `4022` | S | room detail (room name + flags) |
| `5200` / `5203` | C/S | refresh / player list (65 B for 1 player, 107 B for 2) |
| `5210` | S | broadcast: player joined |
| `5240` | S | broadcast: player left — `[player idx][reason]`, reason `00` = left room, `0e` = battle over |
| `5310` / `5311` | C/S | room state toggle (value `0103`) |
| `5320` / `5321` | C/S | room state toggle (value `0102`) |
| `5360` / `5361` | C/S | ready / unready (value `0101`) |
| `5110` / `5111` | C/S | **leave room** |
| `5380` / `5381` | C/S | push acknowledgement — client sends it after receiving any `52xx` broadcast |

### 战斗 / battle

| op | dir | meaning |
|---|---|---|
| `5220` / `5221` | C/S | **start battle**; reply is a 99-byte opening snapshot pushed to everyone |
| `6000` / `6110` | C/S | poll / battle state frame, fixed 21 bytes; first byte counts down (32 → 8) |
| `6220` / `6221` | C/S | **player action sync**; server relays payload verbatim, prefixing one flag byte |
| `6120` | C | numeric parameter report (2-byte BE integer) |
| `6150` | C | numeric parameter report (2-byte BE integer) |
| `6140` / `6141` | C/S | end / surrender |
| `6330` / `6331` / `6332` | S/C | settlement token exchange (8 random bytes each) |
| `6400` / `6401` | C/S | **leave battle, back to room** |

## 已确认的结论 / Established findings

- Room name is **not** sent by the client. Two runs with different titles typed in
  the UI still produced `"123456"` from the server (`4022` / `4021`). It is a
  server-side constant in this build.
- Player records embed a 32-byte account name preceded by `13 00` in `5203`,
  `5210`, `5221`, `3401` and `1107`.
- `5203` grows by exactly 42 bytes per additional player.
- Battle state frames (`6110`) are byte-identical for both clients: the server is
  the authoritative state source, clients never sync peer-to-peer.
- `6220` is the single channel for player actions. Two payload lengths were seen:
  5 bytes (periodic) and 14 bytes (fires). The 14-byte form is the ammunition/
  action packet; its coordinate encoding is still unsolved.

## 尚未解决 / Open questions

- Coordinate encoding inside `6220` (leading `c1 50` / `85 50` / `74 50` patterns).
- Movement packets: never captured — the test player did not move during the
  battle run. This is the biggest gap in the current dataset.
- Meaning of the five `4021` entries `0001`..`0005`.
- `2302` / `5380` encryption.
- Battle `6110` first-byte semantics (mostly decreasing, not monotonic).

## 文件 / Files

Release assets:

| file | contents |
|---|---|
| `tank-battle-2players.pcapng` | 1325 frames / 126 KB / 599 s — two clients, full battle run |
| `tank-battle-hex.txt` | deduplicated frame table: time, stream, direction, length, opcode, full hex |
| `tank-battle-payload.txt` | raw `tshark` export, one line per TCP segment |
| `battle-protocol-analysis.md` | detailed Chinese analysis: timeline, byte layouts, hypotheses |
| `room-protocol-pcaps.zip` | earlier single-client room-flow captures |

Stream numbering inside the battle pcapng:

| stream | role | port |
|---|---|---|
| 0 | client A login | 41812 |
| 1 | client A game | 41820 |
| 2 | client B login | 41812 |
| 3 | client B game | 41820 |

## 声明 / Disclaimer

Captured from a private, self-hosted server for interoperability research.
No game binaries or assets are redistributed here. Account names are test accounts.