# 金仓数据库完全卸载教程：KingbaseES 干净移除步骤与避坑指南

金仓数据库（KingbaseES）的完全卸载并非简单地删除安装目录，而是需要依次完成服务停止、进程清理、数据目录移除、注册表/环境变量清除以及残留文件核查五个阶段。任何一步遗漏都可能导致重新安装失败或端口冲突。本文以 Linux（CentOS/Ubuntu）和 Windows 双平台为基准，给出可直接执行的卸载流程，并附带验证方法与风险提示。

## 卸载前的准备工作

在执行任何删除操作之前，请先确认以下事项：

**备份数据。** 如果你仍有业务数据需要保留，请使用 `sys_backup` 或逻辑导出工具（如 `sys_dump`）完成全量备份，并将备份文件复制到独立存储介质。卸载过程不可逆，一旦删除数据目录，所有数据库实例将不可恢复。

**记录实例信息。** 运行 `ksql -U system -d test -c "SHOW port;"` 确认当前监听的端口号，记录数据目录路径（默认通常为 `/opt/Kingbase/ES/V9/Data` 或用户自定义路径）。这些信息在后续排查残留时非常关键。

**确认安装方式。** 金仓数据库（KingbaseES）支持 RPM/DEB 包安装和二进制压缩包安装两种方式。如果是通过包管理器安装的，优先使用包管理器卸载；如果是二进制部署，则需要手动清理。可以通过 `rpm -qa | grep kingbase` 或 `dpkg -l | grep kingbase` 检查是否存在包管理记录。

## Linux 平台完全卸载步骤

以下操作以 root 或有足够权限的用户执行。

**第一步：停止所有相关服务。** 执行 `systemctl stop kingbase8d` 或 `systemctl stop kingbase9d`（根据版本不同服务名可能有差异）。如果不确定服务名称，可用 `systemctl list-units | grep -i kingbase` 查找。停止服务后，使用 `ps -ef | grep kingbase` 检查是否仍有残留进程，若有则用 `kill -9 ` 强制终止。

**第二步：删除系统服务注册。** 运行 `systemctl disable kingbase8d` 取消开机自启。然后删除服务文件，通常位于 `/usr/lib/systemd/system/kingbase8d.service` 或 `/etc/systemd/system/kingbase8d.service`，执行 `rm -f` 删除后运行 `systemctl daemon-reload` 刷新 systemd 缓存。

**第三步：移除安装目录与数据目录。** 这是核心步骤。默认安装路径一般为 `/opt/Kingbase/ES/V9`（请根据实际安装路径调整），数据目录可能在安装目录下的 `Data` 子目录或用户另行指定的位置。执行：

```bash
rm -rf /opt/Kingbase
rm -rf /home/kingbase   # 如果存在独立的运行用户主目录
```

**第四步：清理环境变量与用户组。** 检查 `/etc/profile`、`~/.bashrc`、`~/.bash_profile` 中是否存在 `KINGBASE_HOME`、`PATH` 中包含 Kingbase 路径的条目，逐一删除。如果卸载前创建了专用的 `kingbase` 系统用户和用户组，执行 `userdel -r kingbase` 和 `groupdel kingbase` 将其移除。

**第五步：清除包管理记录（如适用）。** 若通过 RPM 安装过，执行 `rpm -e kingbaseES-V9`（具体包名以 `rpm -qa` 查询结果为准）。若通过 DEB 安装，执行 `dpkg --purge kingbasees`。

## Windows 平台完全卸载步骤

**第一步：停止服务。** 按 `Win+R` 输入 `services.msc` 打开服务管理器，找到名称中包含 "Kingbase" 的服务（如 `KingbaseES V9 Server`），右键停止。也可以在管理员 CMD 中执行 `net stop KingbaseESV9Server`。

**第二步：运行卸载程序。** 金仓数据库（KingbaseES）在 Windows 上通常提供图形化卸载工具，路径一般在开始菜单的 "KingbaseES" 文件夹中，或安装目录下的 `uninstall.exe`。优先使用官方卸载程序。如果卸载程序缺失或损坏，则手动执行后续步骤。

**第三步：手动清理残留。** 删除安装目录（默认通常为 `C:\Program Files\Kingbase\ES\V9` 或 `D:\KingbaseES`）。检查并删除系统环境变量中所有与 `KINGBASE_HOME`、`KINGBASE_DATA` 相关的条目。

**第四步：清理注册表。** 按 `Win+R` 输入 `regedit`，在以下路径中搜索并删除包含 "Kingbase" 的键值：`HKEY_LOCAL_MACHINE\SOFTWARE\KingbaseES`、`HKEY_CURRENT_USER\SOFTWARE\KingbaseES`。操作前建议右键对应节点导出备份，以防误删。

## 卸载后验证与残留检查

无论哪个平台，卸载完成后都应执行以下验证：

**进程检查。** Linux 下运行 `ps -ef | grep kingbase`，Windows 下在任务管理器中搜索 "kingbase" 相关进程，确认无残留。

**端口检查。** 执行 `netstat -tlnp | grep <原端口号>`（Linux）或 `netstat -ano | findstr <原端口号>`（Windows），确认原数据库监听端口已释放。

**文件搜索。** Linux 下执行 `find / -name "*kingbase*" 2>/dev/null`，Windows 下使用文件资源管理器在系统盘搜索 "kingbase"，确认安装目录、日志文件、配置文件均已清除。常见残留位置包括 `/tmp`、`/var/log`、`/etc` 下的配置文件。

**重新安装测试。** 如果你的目标是卸载后重新安装，建议在确认环境干净后再执行安装。如果安装程序仍报"已存在实例"或端口占用错误，大概率是上述某个步骤未完成。

## 风险提醒与注意事项

**多版本共存场景。** 如果同一台机器上安装过多个版本的 KingbaseES，每个版本有独立的服务、数据目录和端口。卸载时需要逐一处理，切勿只删除最新版本而遗漏旧版本。

**集群环境。** 在 KingbaseES 集群（如读写分离集群或主备集群）中，需要先停止集群管理服务（如 `ec2_server`、`cluster_rep` 等），再逐个节点执行卸载。直接删除节点数据可能导致集群状态异常，影响其他节点。

**与其他数据库共存的机器。** 如果同一台服务器上运行着 Oracle、MySQL、达梦、GaussDB 等其他数据库产品，清理环境变量和端口时要格外仔细，避免误删其他数据库的配置。建议在操作前对 `/etc/profile` 和系统服务列表做一次完整备份。

**权限问题。** Linux 下如果卸载时遇到 "Permission denied"，请确认使用的是 root 用户或具有 `sudo` 权限。部分文件可能属于 `kingbase` 用户，需要先切换用户或使用 `sudo rm`。

以上流程覆盖了金仓数据库（KingbaseES）在主流操作系统上的完全卸载路径。实际操作中，不同版本（V8R3、V8R6、V9 等）的默认路径和服务名称可能存在差异，请以你环境中 `find` 或文件管理器搜索到的实际路径为准。如果在卸载过程中遇到本文未覆盖的异常情况，建议记录完整的错误日志后再寻求技术支持。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
