# obs-node-notes

Run log for a mainnet Flow observer (unstaked, observer mode) on a 2 vCPU / 8 GB
VPS. Ingest only, no staking key, no transactions.

`eth:` lines predate this node: they cover the upstream JSON-RPC endpoint used for
signature work before the observer moved in.

Heights are sealed heights from the local API. Disk is `/home` usage.

## Log

### 2026-08-17 23:34

- peer count 12
- sealed height 172,191,307, peers 14, disk 12%
- rss 1158 MB

### 2026-08-17 23:55

- sealed height 172,282,614, peers 10, disk 12%
- rss 1102 MB

### 2026-08-18 00:16

- sealed height 172,373,922, peers 9, disk 12%
- rss 1097 MB

### 2026-08-19 23:27

- restart after oom, raised limits: oom killed the process at 03:12; badger cache cut to 512 MB, restarted, height recovered from WAL
- rss 1017 MB

### 2026-08-20 22:20

- sealed height 172,556,537, peers 10, disk 13%
- rss 1387 MB

### 2026-08-21 00:21

- rpc probe ok
- sealed height 172,647,844, peers 12, disk 13%
- rss 1143 MB

### 2026-08-24 23:19

- sealed height 172,739,151, peers 9, disk 13%
- rss 1469 MB

### 2026-08-24 23:42

- peer count drop after restart
- peers 14 -> 9 after restart, back to 13 within 6m
- rss 1412 MB

### 2026-08-25 21:13

- resync from snapshot: state rebuilt from the current spork snapshot; old datadir archived
- rss 1186 MB

### 2026-08-25 22:44

- sealed height 173,013,074, peers 8, disk 14%
- rss 1409 MB

### 2026-08-26 00:07

- checkpoint write timing
- checkpoint write 1.8 s, WAL 41 MB between flushes
- rss 1095 MB

### 2026-08-27 23:12

- sealed height 173,195,688, peers 12, disk 15%
- rss 1297 MB

### 2026-08-31 22:15

- disk 24%, prune disabled
- sealed height 173,286,996, peers 9, disk 15%
- rss 1239 MB

### 2026-09-02 21:04

- sealed height 173,378,303, peers 10, disk 15%
- rss 1020 MB

### 2026-09-08 21:46

- log rotation tweak
- rotated at 200 MB, kept 5
- rss 1464 MB

### 2026-09-09 22:14

- sealed height 173,560,918, peers 14, disk 16%
- rss 1166 MB

### 2026-09-19 10:01

- sealed height 173,652,225, peers 12, disk 16%
- rss 1380 MB

### 2026-09-21 21:57

- stalled 4m, peer churn: no new blocks for 4m, 6 peers dropped in 90s; reconnect recovered without restart
- rss 1131 MB

### 2026-09-23 23:29

- restart, same config: restart to clear peer churn; same config, no data loss
- rss 973 MB

### 2026-09-26 11:45

- sealed height 173,926,148, peers 8, disk 17%
- rss 1104 MB

### 2026-09-30 23:33

- version bump 0.52.0
- sealed height 174,017,455, peers 13, disk 17%
- rss 1473 MB

### 2026-10-10 11:20

- observer api probe
- local REST answers getBlockByHeight in 3 ms
- rss 1451 MB

### 2026-10-18 15:40

- eth: fallback endpoint
- primary returned 429 on 12% of calls, switched to fallback
- endpoint read-only, no keys on host
- rss 1002 MB

### 2026-11-07 11:37

- eth: height 21.4m
- endpoint read-only, no keys on host
- rss 1117 MB

### 2026-11-18 22:04

- eth: prune to 3 days
- prune window 3 days, db 61 GB -> 38 GB
- endpoint read-only, no keys on host
- rss 1236 MB

### 2026-11-20 23:15

- flow: mainnet bootstrap
- sealed height 174,565,726, peers 9
- rss 2610 MB

### 2026-12-01 22:09

- flow: sealed tip 174,565,727, peers 9
- rss 2610 MB
