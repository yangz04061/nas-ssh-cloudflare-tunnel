# DSM：通过 Cloudflare Tunnel 开放 SSH（NAS 端操作清单）

## 目标

外部笔记本要能用 `ssh nas` 免密登录这台 Synology DS225+（DSM），登录用户 `yangz0406`，端口 22。

链路：笔记本 `cloudflared access ssh` → Cloudflare Access（Service Token）→ Cloudflare Tunnel → 本机 Docker 容器 `cloudflared-ssh`（host 网络）→ `localhost:22`（DSM sshd）。

路由器上不开放任何端口。

## 执行规则（给 NAS 上的 AI）

1. 按顺序执行。每一步都有"通过条件"，不满足就**停止并报告**，不要自己想办法绕过。
2. 标 **[人工]** 的步骤必须由用户本人在自己的 SSH 终端里完成，AI 不要代做，也不要索要 token。
3. 不要打印、记录或回显 Tunnel token。不要执行 `cat tunnel.env`、`docker inspect` 或 `env`。
4. 不要修改 `/etc/ssh/sshd_config`、防火墙、路由器或 DSM 网络设置。
5. 不要删除 `authorized_keys` 里已有的其他公钥。
6. 不要运行 Cloudflare 控制台给出的那条 `docker run ... --token ...` 原命令。

## 前置条件（用户已在 Cloudflare 完成或正在进行）

- 已建 Service Token `kiro-laptop`。
- 已建 Access 应用 `ssh-nas.<DOMAIN>`，策略为 Service Auth。
- 已建 Tunnel `nas-ssh`（Docker），控制台页面停在 "Waiting for your Tunnel to connect"。
- 主机名路由（`ssh-nas` → SSH `localhost:22`）要等本清单第 4 步完成后，由用户在控制台添加。

---

## 第 1 步 [AI] 预检查

```sh
id yangz0406
uname -m
ls -ld /volume1 /volume1/docker 2>&1
ls -ld /var/services/homes/yangz0406 2>&1
DOCKER=$(command -v docker || echo /usr/local/bin/docker); echo "DOCKER=$DOCKER"
sudo "$DOCKER" version --format '{{.Server.Version}}'
sudo /usr/bin/sshd -T 2>/dev/null | grep -Ei '^(port|pubkeyauthentication|authorizedkeysfile|strictmodes|allowusers|allowgroups) '
sudo netstat -ltn 2>/dev/null | grep -E '[:.]22[[:space:]]' || sudo ss -ltn | grep -E ':22[[:space:]]'
```

通过条件：
- `id` 输出里包含 `administrators`。DSM 只允许管理员组用户 SSH 登录。
- `uname -m` = `x86_64`。
- `/volume1/docker` 存在。不存在就停止，报告"请在 DSM 里创建共享文件夹 docker（安装 Container Manager 时一般会自动创建）"。
- home 目录存在。不存在就停止，报告"需在 控制面板 → 用户与群组 → 高级 → 启用家目录服务"。
- docker 能输出版本号。
- `port 22`、`pubkeyauthentication yes`。如果有 `allowusers` / `allowgroups`，要包含 `yangz0406` 或它所在的组。
- 有程序在监听 22 端口。

把以上输出原样报告给用户，再继续。

---

## 第 2 步 [AI] 安装笔记本公钥

公钥只有一行，属于笔记本 `kiro-laptop-to-nas`，不是机密：

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAILtz6jGvb/dwU9RWqPrMjw26dXz/BpYHcEijoa8qLsM0 kiro-laptop-to-nas
```

执行：

```sh
H=/var/services/homes/yangz0406
KEY='ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAILtz6jGvb/dwU9RWqPrMjw26dXz/BpYHcEijoa8qLsM0 kiro-laptop-to-nas'
sudo mkdir -p "$H/.ssh"
sudo touch "$H/.ssh/authorized_keys"
sudo grep -qxF "$KEY" "$H/.ssh/authorized_keys" || echo "$KEY" | sudo tee -a "$H/.ssh/authorized_keys" >/dev/null
# sshd StrictModes 要求 home 和 .ssh 不能被组/其他用户写
sudo chown yangz0406 "$H" "$H/.ssh" "$H/.ssh/authorized_keys"
sudo chmod 755 "$H"
sudo chmod 700 "$H/.ssh"
sudo chmod 600 "$H/.ssh/authorized_keys"
ls -ld "$H" "$H/.ssh" "$H/.ssh/authorized_keys"
sudo grep -c 'kiro-laptop-to-nas' "$H/.ssh/authorized_keys"
```

通过条件：
- 权限依次为 `drwxr-xr-x`、`drwx------`、`-rw-------`（末尾可能多一个 `+`，表示 DSM ACL），属主都是 `yangz0406`。
- 最后一行输出 `1`。

---

## 第 3 步 [人工] 保存 Tunnel token

**由用户本人**在自己登录的 DSM SSH 终端里执行，AI 不要执行这一步。

先在 Cloudflare 控制台 Tunnel 页面点 "Run tunnel with Docker" 右边的复制按钮。然后执行下面的命令，提示出现时粘贴：可以只粘 token，也可以粘整条命令。粘贴时屏幕不显示内容，粘完按回车。

```sh
sudo mkdir -p /volume1/docker/cloudflared-ssh
printf 'Tunnel token or full docker command: '; stty -echo; read -r T; stty echo; echo
T=$(printf '%s' "$T" | sed 's/.*--token[ =]*//; s/[[:space:]].*//')
printf 'TUNNEL_TOKEN=%s\n' "$T" | sudo tee /volume1/docker/cloudflared-ssh/tunnel.env >/dev/null
unset T
sudo chmod 600 /volume1/docker/cloudflared-ssh/tunnel.env
sudo chown root:root /volume1/docker/cloudflared-ssh/tunnel.env
```

完成后告诉 AI："token 已保存"。

### 第 3 步校验 [AI]（不显示 token 内容）

```sh
sudo ls -l /volume1/docker/cloudflared-ssh/tunnel.env
sudo grep -c '^TUNNEL_TOKEN=eyJ' /volume1/docker/cloudflared-ssh/tunnel.env
sudo awk -F= '/^TUNNEL_TOKEN=/{print length($0)-13}' /volume1/docker/cloudflared-ssh/tunnel.env
```

通过条件：
- 权限 `-rw-------`，属主 `root`。
- 第二条输出 `1`。
- 第三条（token 长度）大于 100。

不通过就停止，请用户重做第 3 步。

---

## 第 4 步 [AI] 启动 cloudflared 容器

```sh
DOCKER=$(command -v docker || echo /usr/local/bin/docker)
sudo "$DOCKER" pull cloudflare/cloudflared:latest
sudo "$DOCKER" rm -f cloudflared-ssh 2>/dev/null
sudo "$DOCKER" run -d \
  --name cloudflared-ssh \
  --restart unless-stopped \
  --network host \
  --env-file /volume1/docker/cloudflared-ssh/tunnel.env \
  cloudflare/cloudflared:latest \
  tunnel --no-autoupdate run
sleep 20
sudo "$DOCKER" ps --filter name=cloudflared-ssh --format '{{.Names}} {{.Status}}'
sudo "$DOCKER" logs --tail 40 cloudflared-ssh 2>&1 | grep -Ei 'Registered tunnel connection|ERR' | sed -E 's/eyJ[A-Za-z0-9_=+\/-]+/<redacted>/g'
```

通过条件：
- 容器状态为 `Up ...`，不是 `Restarting`。
- 至少有 1 条 `Registered tunnel connection`，正常为 4 条。
- 没有持续重复的 `ERR`。

不通过就停止，报告下面这条命令的输出：

```sh
sudo "$DOCKER" logs --tail 80 cloudflared-ssh 2>&1 | sed -E 's/eyJ[A-Za-z0-9_=+\/-]+/<redacted>/g'
```

说明：
- cloudflared 不依赖 nf_tables，可以直接在 DSM 的 Docker 里运行，不需要 `--privileged`。
- 必须用 `--network host`。不加的话，容器里的 `localhost:22` 指向容器自己，连不到 DSM 的 sshd。

通过后告诉用户：
> 隧道已连接。请回到 Cloudflare 控制台 Tunnel 页面，确认 Connection Status 已连接，点 Continue，添加路由：Subdomain `ssh-nas`、你的域名、Service Type **SSH**、URL `localhost:22`。

---

## 第 5 步 [AI] 用户添加路由后的检查

```sh
DOCKER=$(command -v docker || echo /usr/local/bin/docker)
sleep 10
sudo "$DOCKER" logs --since 5m cloudflared-ssh 2>&1 | grep -Ei 'Updated to new configuration|ingress|ssh' | sed -E 's/eyJ[A-Za-z0-9_=+\/-]+/<redacted>/g' | tail -20
```

通过条件：日志里出现 `Updated to new configuration`，并且 ingress 里包含 `ssh-nas.<DOMAIN>` 和 `ssh://localhost:22`。

到这里 NAS 端就完成了。剩下的连通测试由笔记本端执行（`ssh -o BatchMode=yes nas "hostname; whoami"`）。

---

## 回滚（只在用户要求时执行）

```sh
DOCKER=$(command -v docker || echo /usr/local/bin/docker)
sudo "$DOCKER" rm -f cloudflared-ssh
sudo rm -rf /volume1/docker/cloudflared-ssh
sudo sed -i '/kiro-laptop-to-nas$/d' /var/services/homes/yangz0406/.ssh/authorized_keys
```

Cloudflare 侧（用户在网页上操作）：删除 Tunnel `nas-ssh`、Access 应用 `ssh-nas.<DOMAIN>`、Service Token `kiro-laptop`。
