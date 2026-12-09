---
title: 在用户态运行 Tailscale(d)
published: 2026-12-09
tags: [Tailscale, Linux]
category: app::tailscale
---

我们在使用 Tailscale 时可能有在单设备运行多个 Tailscale 账户/连接的需求, 例如每个用户以自己的身份连接至 Tailscale

为此, 我们可以在用户态运行 Tailscaled (守护进程), 以便每个用户的数据与连接可以隔离

## 解决

在

```path
/etc/systemd/user/tailscaled.service
```

写入

```ini
[Unit]
Description=Tailscale node agent (userspace)
Documentation=https://tailscale.com/docs/

[Service]
# randomly by default
Environment="PORT=0"
# %E -> ~/.config/tailscale/env
EnvironmentFile=-%E/tailscale/env

ExecStart=/usr/bin/env tailscaled \
  --tun=userspace-networking \
  --state=%S/tailscale/tailscaled.state \
  --socket=%t/tailscale/tailscaled.sock \
  --port=${PORT} \
  $FLAGS

Restart=on-failure
Type=notify

# %t -> /run/user/<UID>/tailscale
# %S -> ~/.local/state/tailscale
# %C -> ~/.cache/tailscale
RuntimeDirectory=tailscale
RuntimeDirectoryMode=0755
StateDirectory=tailscale
StateDirectoryMode=0700
CacheDirectory=tailscale
CacheDirectoryMode=0750

[Install]
WantedBy=default.target
```

后重载配置并为对应用户启动/启用服务

```sh
sudo systemctl -M <user>@ --user daemon-reload
sudo systemctl -M <user>@ --user enable --now tailscaled
```

最后, 使用目标用户运行 Tailscale 初始化并携带参数 `--socket="$XDG_RUNTIME_DIR/tailscale/tailscaled.sock"` 即可

> [!NOTE]
> 可以设置终端 alias 以便直接使用 userspace 的 tailscale cli
> ```sh
> alias tailscale-user='tailscale --socket="${XDG_RUNTIME_DIR:-/run/user/$(id -u)}/tailscale/tailscaled.sock"'
> ```
>  
> 或者将 wrapper 写入本地 bin
> ```sh
> LOCAL_TAILSCALE="${HOME}/.local/bin/tailscale"
> 
> mkdir -p "$(dirname "${LOCAL_TAILSCALE}")"
> cat <<'EOF' >"${LOCAL_TAILSCALE}"
> #!/usr/bin/env sh
> 
> exec /usr/bin/tailscale --socket="${XDG_RUNTIME_DIR:-/run/user/$(id -u)}/tailscale/tailscaled.sock" "$@"
> EOF
> chmod +x "${LOCAL_TAILSCALE}"
> ```
>   
> 可选的, 要是后者脚本运行后仍旧就为全局的 tailscale cli (可使用 `which tailscale` 查看) 请运行
> ```sh
> rehash
> ```
