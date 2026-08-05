# suoha · 一键梭哈（去广告版）

Xray + Cloudflare Argo Tunnel 一键脚本（原版去除帕斯云广告后的干净版本）。

## 一键运行

```bash
curl -sL https://raw.githubusercontent.com/xiaoli8571/suoha/main/suoha.sh -o suoha.sh && chmod +x suoha.sh && bash suoha.sh
```

## 功能

- **模式 1 · 梭哈模式**：无需 Cloudflare 域名，自动创建 Argo Quick Tunnel，生成 vmess/vless 链接（重启后失效）
- **模式 2 · 安装服务**：需要 Cloudflare 托管域名，手动绑定 ARGO Tunnel 后安装 systemd / openrc 服务（重启不失效）
- **模式 3 · 卸载服务** / **模式 4 · 清空缓存** / **模式 5 · 管理服务**

## 支持的系统

Debian / Ubuntu / CentOS / Fedora / Alpine（自动识别包管理器）

## 与原版的区别

仅删除了帕斯云（pasyun.com）品牌推广内容（ASCII logo、站点广告、口号），所有功能代码未改动。

## 说明

- 生成的链接中 `add` 字段默认为 `cloudflare.182682.xyz`（作者优选 IP 域名），可自行替换为 CF 优选 IP
- 梭哈模式生成的链接保存在运行目录的 `v2ray.txt`
- 安装服务模式的授权文件在 `/root/.cloudflared/`

## 免责声明

本项目仅供学习研究使用，请遵守当地法律法规。
