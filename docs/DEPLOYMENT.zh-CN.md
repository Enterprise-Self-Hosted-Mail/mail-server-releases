# Linux 部署

安装和启动均由 Rust 程序完成，不依赖 Python。发行归档包含内嵌服务程序和控制台资源的 romimail-installer。先通过可信发布渠道的摘要校验整个安装器，再以 root 运行进入分步向导；--help 查看全部选项，--yes 使用非交互参数。

已上传的 [Linux x64 安装器及校验文件](https://github.com/Enterprise-Self-Hosted-Mail/mail-server-releases/releases/tag/installer-v0.0.1-a08c411) 未携带现成部署目录或客户业务数据。下载两个附件后使用 `sha256sum -c romimail-installer-linux-x64.sha256` 校验，再设置可执行权限并启动。具体版本、包内清单及公开发布者元数据见[发行内容与数据边界](RELEASE-CONTENTS.md)。

向导填写程序目录、数据目录和非 root 服务用户；支持已有用户或创建专用系统用户。程序目录默认 /opt/romimail，运行数据默认保存到其中的 .data/。程序和 systemd 单元归 root 管理，数据归服务用户。安装前配置 DNS、TLS、反向代理及防火墙；HTTP 监听用于反向代理，向导默认协议绑定 0.0.0.0，直接启动程序的缺省绑定仍为回环地址。

部署模式、数据库和协调器分别选择：--deployment single|cluster、--storage rocks|postgres、--coordinator disabled|redis。单节点默认 RocksDB，使用 storage/rocks，不询问数据库用户名或密码。单节点选择 PostgreSQL 时填写主机、数据库、用户和 --postgres-password-file，协调器默认关闭，不要求 Redis。集群要求 PostgreSQL 及共享协调器，当前构建支持 Redis，此时还需 --redis-url-file。单节点也可主动选择 Redis。安装器使用已有外部数据库，创建首节点，不提供加入已有集群的向导。

首次安装需填写 --hostname、--domain、--public-url 和 --license-file。TLS 链与私钥一起提供 --tls-certificate-file、--tls-key-file。许可证文件应为签发者给出的签名令牌。敏感输入以受限文件交给后端，成功后删除安装器创建的输入副本；原始输入文件由操作者管理。

安装器以选定用户执行 romimail --init，完成初始化并退出，再创建和启动 systemd 服务。服务单元设置 User、Group、RuntimeDirectory、低端口能力与数据写入范围，ExecStart 只使用 --data-dir。默认程序日志进入 systemd journal。安装和更新后默认保留安装器；仅显式传入 --delete-installer 时，才在健康检查通过、回执完成后删除安装器自身。

更新时使用新的安装器运行 --update；自定义程序目录时同时提供 --install-dir。更新复用原数据目录、用户、许可证和配置，不要求邮件域。更新失败保留数据及安装器，服务可能保持停止，须检查 journalctl 和原状态后恢复，不自动重建或回退数据库。

.data/config/ 保存主机、监听、公开配置、存储指针和初始化回执，identity/ 保存固定实例及 Exchange 身份，secrets/ 保存含凭据的初始化参数、数据库密码、TLS 私钥及 administrator.yaml，license/ 保存正式授权，certificates/ 保存公开证书链，storage/ 保存本地主库和控制台资源。事件、告警和通知状态保存在主数据库，logs/ 如有使用只存程序日志。进程锁在 /run/服务名/，直接启动缺省 .data/run/。

不使用安装器时，romimail --help 提供直接安装参数；--init 表示初始化或验证后退出，常规启动只需 --data-dir。初始化中断保留 initialization.started 并拒绝自动重放，检查状态后再处理。此代码仅支持当前数据布局，不适配已移除的旧安装流程。
