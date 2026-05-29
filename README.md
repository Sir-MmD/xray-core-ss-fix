# Xray-Core (Shadowsocks Fix)

This repository fixes a bug where multi-user Shadowsocks configurations (`aes-256-gcm`, `chacha20-ietf-poly1305`) fail to start with an "unsupported cipher" error if the client-level method is left empty. 

## Patching

To apply this fix to a fresh source code directory:

```bash
patch -p0 < shadowsocks.patch
```

## Build

Compile the fixed executable using Go:

```bash
go build -o xray -trimpath -ldflags "-s -w" ./main
```
