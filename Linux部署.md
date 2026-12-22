<!-- slug: linux -->
<!-- chapter: 开始 -->
# 4. Linux 部署

Linux 上推荐用安装包自带的 `install.sh`：它会安装程序、创建受限用户、注册 systemd 服务、启动并打印初始管理员密码。也可以用便携方式直接前台运行。

## 4.1 安装包方式（推荐）

```bash
tar -xzf carp-2.4.1-linux-amd64.tar.gz
cd carp-2.4.1-linux-amd64
sha256sum -c SHA256SUMS
sudo ./install.sh
```

`install.sh` 会调用程序内置的 `install` 子命令（等价于 `/opt/carp/carp install`），常用参数：

| 参数 | 作用 | 默认 |
|---|---|---|
| `--prefix <dir>` | 安装目录 | `/opt/carp` |
| `--user <name>` | 运行服务的系统用户 | `carp` |
| `--port <n>` | 监听端口 | `50011` |
| `--data <dir>` | 数据目录 | `<prefix>/date` |
| `--no-service` | 只复制文件，不注册 systemd | 关 |
| `--dry-run` | 只打印将要做什么（可不用 root） | 关 |
| `--no-credentials` | 安装摘要中不打印初始管理员密码 | 关 |

安装后的布局：

- 程序：`/opt/carp/carp`
- 用户数据：`/opt/carp/date/`（数据库、直存文件、初始密码）
- 集中配置：`/opt/carp/conf/`（`carp.env`、`carp.service`、`logs/`、`run/`、`tmp/`、`backups/`）
- `/etc/systemd/system/carp.service`：指向 `/opt/carp/conf/carp.service` 的软链接（systemd 要求在 `/etc/systemd/system` 有入口）
- 不再创建 `/usr/local/bin/carp` 或把配置文件放在安装目录之外

安装后请使用绝对路径：

```bash
sudo /opt/carp/carp doctor      # 自检
sudo /opt/carp/carp             # 运维菜单
```

安装摘要里会显示访问地址、数据目录、配置文件和 `admin` 的初始密码；密码同时写入 `<data>/bootstrap/initial-admin.txt`，首次修改密码后自动删除。

## 4.2 便携方式

```bash
chmod +x carp
./carp serve
```

- 不需要 root，也不需要 systemd。
- 数据默认写在程序旁边的 `date/`，配置、日志和临时文件写在程序旁边的 `conf/`；也可用 `-data /path/to/data`、`-conf /path/to/conf` 指定。
- `Ctrl+C` 会优雅退出。
- 适合临时试用，或放进自己的进程管理器（如 supervisord）里托管。

## 4.3 服务管理

```bash
sudo systemctl status carp     # 查看状态
sudo systemctl restart carp    # 重启（改配置后）
sudo systemctl stop carp       # 停止
sudo systemctl disable carp    # 取消开机自启
journalctl -u carp -f          # 跟随 journald 日志
sudo tail -f /opt/carp/conf/logs/carp.log   # 读取日志文件（文件名以实际为准）
```

如果安装时用了 `--no-service`，可以手动生成 unit 并在安装目录保存它：

```bash
sudo /opt/carp/carp gen-unit --prefix /opt/carp --port 50011 > /opt/carp/conf/carp.service
sudo ln -sf /opt/carp/conf/carp.service /etc/systemd/system/carp.service
sudo systemctl daemon-reload
sudo systemctl enable --now carp
```

生成的 unit 会把 `CARP_CONF_DIR`、`CARP_LOG_DIR`、`TMPDIR` 指向 `/opt/carp/conf` 下的相应目录，并不会启用 `PrivateTmp` 之类把临时文件放到安装目录之外的选项。

## 4.4 目录与权限

| 路径 | 内容 | 权限建议 |
|---|---|---|
| `/opt/carp/carp` | 程序 | 0755 |
| `/opt/carp/date/` | 数据库、直存文件、初始密码 | 0700，属主为运行用户 |
| `/opt/carp/conf/` | 配置、unit、日志、运行状态、临时目录 | 属主为运行用户 |
| `/opt/carp/conf/carp.env` | 配置（环境变量） | 0600 |
| `/opt/carp/conf/backups/` | 备份输出 | 运行用户可写 |
| `/opt/carp/scripts/` | 安装包附带的备份、恢复、健康检查脚本 | — |

手工拷贝或移动过数据目录后，务必修正属主：

```bash
sudo chown -R carp:carp /opt/carp/date /opt/carp/conf
```

## 4.5 常用运维命令

| 目的 | 命令 |
|---|---|
| 自检 | `sudo /opt/carp/carp doctor` |
| 交互菜单 | `sudo /opt/carp/carp` |
| 修改配置 | `sudo /opt/carp/carp config`（改完 `sudo systemctl restart carp`） |
| 查看配置 | `sudo /opt/carp/carp config --show` |
| 服务管理 | `sudo /opt/carp/carp service status\|start\|stop\|restart` |
| 备份 | `sudo /opt/carp/scripts/backup.sh` |
| 恢复演练 | `sudo /opt/carp/scripts/restore.sh --list` |
| 升级 | `sudo /opt/carp/carp upgrade --binary <新二进制>` |
| 重置管理员密码 | `sudo /opt/carp/carp reset-admin-password` |

## 4.6 升级

```bash
sudo /opt/carp/scripts/backup.sh
sudo /opt/carp/carp upgrade --binary ./carp --prefix /opt/carp --port 50011
```

`/opt/carp/carp upgrade` 会：停止服务 → 备份现有二进制 → 替换 → 启动 → 等健康检查通过；失败会自动换回旧二进制。旧的二进制会保留为 `carp.bak-<时间戳>`，需要时手工回滚。

v2.4.1 首次从旧版升级时，数据不会自动从 `/opt/carp/data` 搬到 `/opt/carp/date`，旧 `/opt/carp/carp.env` 也不再作为新配置使用。请先停止服务，把数据迁到 `/opt/carp/date`，再把自定义配置合并进 `/opt/carp/conf/carp.env`。详见 [[升级与备份]]。

## 4.7 卸载

```bash
sudo /opt/carp/carp uninstall
```

会停止并禁用服务、删除安装目录（**包括 date 数据**）、安装目录内的 unit 及 `/etc/systemd/system/carp.service` 软链接，并删除系统用户。卸载前请先备份；如果只想保留数据后重装，请先手工拷走 `/opt/carp/date` 和需要保留的配置。
