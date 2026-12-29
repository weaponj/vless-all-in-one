# vless-all-in-one

多协议代理一键部署脚本服务端（脚本标识 `v3.4.10`，版本号 `2026.9.15.1`）。

## 一键运行

```bash
curl -fsSL https://raw.githubusercontent.com/weaponj/vless-all-in-one/main/vless-server.sh -o /root/vless-server.sh && chmod +x /root/vless-server.sh && bash /root/vless-server.sh
```

## 架构说明

- **Xray 核心**：处理 TCP/TLS 协议（VLESS / VMess / Trojan / SOCKS / SS2022 等）
- **Sing-box 核心**：处理 UDP/QUIC 协议（Hysteria2 / TUIC 等）

## 支持协议

共 14 种协议：

- VLESS+Reality / VLESS+Reality+XHTTP / VLESS+WS / VLESS-XTLS-Vision
- VMess+WS
- Trojan
- SOCKS5 / SS2022
- Hysteria2 / TUIC
- Snell v4 / Snell v5
- AnyTLS / NaïveProxy

插件支持：Snell v4/v5 与 SS2022 可选启用 ShadowTLS。

## 适配环境

- Alpine / Debian / Ubuntu / CentOS

## 主要路径

- 脚本路径：`/root/vless-server.sh`
- 配置目录：`/etc/vless-reality`
