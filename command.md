plaintext command (Any FFXIV builtin command or Dalamud Plugin command)
```http
POST /command HTTP/1.1
Host: 127.0.0.1:12019
Content-Type: text/plain

/xllog
```
```http
POST /command HTTP/1.1
Host: 127.0.0.1:12019
Content-Type: text/plain

/e MeteionReport: I'm Fine.
```