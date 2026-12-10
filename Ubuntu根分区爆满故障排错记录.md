# Ubuntu 根分区爆满故障排错记录

> 存档用途：复盘本次「开机卡死 → snapd / resolved 启动失败 → sudo 卡死 → 根分区被日志撑爆」完整链路，记录排查命令、判定依据、修复步骤与长效配置，供后续同类故障直接复用。

## 一、故障现象

1. Ubuntu 开机卡在启动流程，反复弹出服务失败：
   - `Failed to start Network Name Resolution`（`systemd-resolved.service`）
   - `Failed to start Snap Daemon`（`snapd.service`）
2. 无法进入桌面 / 登录界面。
3. 终端中执行 `sudo` 命令直接卡死、无响应。
4. 根分区 `/` 接近满载，所有需要写入临时文件、日志、审计记录的系统服务相继阻塞。

## 二、排查前的事实核对

先排除误导性因素，避免把其他分区或 U 盘容量算进根分区。

```bash
df -h /
df -i /
findmnt /
lsblk -f
```

本次确认结果：

- 根分区为 `/dev/sda6`，挂载点 `/`，使用率约 99%。
- `/home` 是独立分区，空间充足，排除用户文件占用。
- `/home` 没满不代表 `/` 没满：两个分区容量、已用空间相互独立。
- 同时检查 inode（`df -i`）：inode 耗尽也会导致无法新建文件，表现与空间满一致。

## 三、用 du 逐级定位占用目录（核心排查环节）

### 3.1 排查原则

统计根分区必须加 `-x`（等价 `--one-file-system`），含义：**只统计与当前目录同一文件系统的目录，不跨越独立挂载点**。

- 不加 `-x`：会进入 `/home`、`/media/U盘` 等挂载点，把其他分区容量算进 `/`，造成误判。
- 必须用 `sudo`：否则 `/root`、部分 `/var` 子目录无权限读取，统计结果偏小。

### 3.2 第一级：根目录一级目录占用

```bash
sudo du -xh / --max-depth=1 2>/dev/null | sort -h
```

本次结果：`/var` 占用 200G+，为根分区最大目录；`/usr`、`/opt`、`/tmp` 等均正常。

### 3.3 第二级：/var 内部占用

```bash
sudo du -xsh /var /var/lib /var/log /var/cache /var/tmp 2>/dev/null
sudo du -x /var --max-depth=1 2>/dev/null | sort -nr
```

本次结果：`/var/log` 为最大子目录。

### 3.4 第三级：/var/log 内部文件排序

```bash
sudo du -x /var/log --max-depth=1 2>/dev/null | sort -nr
ls -lhS /var/log
```

`ls -lhS`：`-S` 按文件大小降序，`-lh` 显示人性化单位。

本次结果：

- `/var/log/syslog`：108 GB
- `/var/log/kern.log`：108 GB

### 3.5 du 无输出 / 输出为空的排坑

执行 `du -xh / --max-depth=1` 后没有任何输出，按以下顺序排查：

1. **根分区为只读挂载**
   ```bash
   mount -o remount,rw /
   ```
   recovery 模式下默认只读，先重挂为可写再统计。

2. **报错被 `2>/dev/null` 吞掉**
   去掉错误重定向，看真实报错：
   ```bash
   sudo du -xh / --max-depth=1
   ```
   重点关注 `I/O error`、`read-only file system`、权限拒绝。

3. **文件系统极度满 / inode 耗尽**
   先看 `df -h /`、`df -i /`，必要时先手动挤出少量空间再跑统计命令。

4. **精简环境使用 busybox 版 du**
   busybox du 不支持 `--max-depth`，改用：
   ```bash
   sudo du -x / | sort -nr | head -20
   ```

5. **文件系统损坏**
   若提示 I/O 错误，不能在挂载状态下修复，需从 Live U 盘启动、未挂载状态下执行 `fsck.ext4 /dev/sda6`。

### 3.6 辅助排查：单个大文件与已删除未释放文件

按大小列出根分区内大于 1G 的文件（不跨文件系统）：

```bash
sudo find / -xdev -type f -size +1G -exec ls -lh {} \; 2>/dev/null | sort -k5 -rh
```

找不到大文件但 `df` 显示占用很高时，检查「文件已删除、进程仍持有句柄」的情况（`du` / `find` 看不到，空间也不会释放）：

```bash
sudo lsof +L1 | sort -k7 -h | tail -30
```

列表中 `deleted` 且体积巨大的文件，需重启对应进程或整机后空间才会释放。

## 四、故障根因

内核 / 某硬件服务循环输出报错日志，rsyslog 无大小限制，导致 `syslog`、`kern.log` 疯涨至各 108 GB，撑满根分区。

连锁因果链：

1. 内核 / 硬件异常 → 无限循环输出报错日志
2. rsyslog 文本日志无上限 → `syslog` / `kern.log` 暴涨
3. `/` 根分区彻底爆满
4. 系统无法写入日志、临时文件、服务缓存、PAM 认证临时文件
5. `snapd`、`systemd-resolved` 启动失败
6. `sudo` 卡死、开机流程阻塞、无法进入桌面

## 五、紧急修复（recovery 模式）

### 5.1 进入恢复模式

1. 开机长按 `Shift` 调出 GRUB 菜单。
2. 选择 `Advanced options for Ubuntu` → 对应内核 `(recovery mode)`。
3. 进入 root shell。

### 5.2 重挂根分区为可写

```bash
mount -o remount,rw /
```

### 5.3 清空超大日志（禁止直接 rm）

运行中的日志文件若直接 `rm`，进程仍持有句柄，空间不会立即释放；必须用截断方式保留文件本身：

```bash
> /var/log/syslog
> /var/log/kern.log
```

### 5.4 确认空间释放

```bash
df -h /
```

使用率下降到 85% 以下后，再执行 `reboot` 验证能否正常开机。

## 六、长效配置：限制日志体积

Ubuntu 存在两套独立日志体系，**必须同时限制**，只改一套无效：

| 体系 | 服务 | 日志位置 | 配置文件 |
| --- | --- | --- | --- |
| systemd 二进制日志 | `systemd-journald` | `/var/log/journal/` | `/etc/systemd/journald.conf` |
| rsyslog 文本日志 | `rsyslog` | `/var/log/syslog`、`kern.log`、`auth.log` | `/etc/logrotate.d/rsyslog` |

### 6.1 限制 journald 总容量

编辑 `/etc/systemd/journald.conf`：

```ini
SystemMaxUse=500M
```

生效：

```bash
sudo journalctl --vacuum-size=500M
sudo systemctl restart systemd-journald
```

### 6.2 配置 rsyslog 日志轮转

编辑 `/etc/logrotate.d/rsyslog`，单文件到 100M 自动轮转，最多保留 4 份：

```
/var/log/syslog
/var/log/kern.log
/var/log/auth.log
{
    su root root
    rotate 4
    size 100M
    missingok
    notifempty
    compress
    delaycompress
    sharedscripts
    postrotate
        /usr/lib/rsyslog/rsyslog-rotate
    endscript
}
```

### 6.3 处理 logrotate 权限报错：严格设置 /var/log 为 root

执行模拟测试时报错：

```bash
sudo logrotate -d /etc/logrotate.d/rsyslog
```

报错原文：

```
skipping /var/log/xxx.log because parent directory has insecure permissions
(it is world writable by group which is not root)
Set su directive in config file to tell logrotate which user/group should be used for rotation.
```

含义：日志所在父目录允许「非 root 的组」写入，logrotate 的安全策略拒绝轮转该日志。

#### 6.3.1 先查看当前真实权限

```bash
ls -ld /var/log
ls -ld /var/log/*
```

本次 Ubuntu 默认状态为 `root:syslog`、权限 `775`，即 `syslog` 组可写，新版 logrotate 因此判定为不安全目录并告警。

#### 6.3.2 严格收紧为 root 独占（本次采用）

```bash
sudo chown root:root /var/log
sudo chmod 0755 /var/log
```

含义：属主和属组都改为 root，权限 `0755`，即只有 root 可写，组和其他用户仅可读、可进入。

若报错指向的是 `/var/log` 下的某个子目录（如第三方程序自建的日志目录），同样逐个收紧：

```bash
sudo chown root:root /var/log/<子目录名>
sudo chmod 0755 /var/log/<子目录名>
```

#### 6.3.3 批量确认没有残留的可写目录

```bash
sudo find /var/log -type d -perm /022 -ls
```

`-perm /022` 表示匹配「组可写」或「其他用户可写」的目录。输出为空即表示 `/var/log` 已全部收紧为 root 掌控。

#### 6.3.4 收紧后的风险与回退方案

`chmod 0755` + `root:root` 后，`rsyslog` 若依赖 `syslog` 组写入会失败，典型表现是日志停止增长或 rsyslog 报权限拒绝。发生后按需回退：

```bash
# 方案 A：恢复发行版默认（组可写）
sudo chown root:syslog /var/log
sudo chmod 0775 /var/log

# 方案 B：保持 root:root 0755，改用 logrotate 的 su 指令绕过校验
# 在 /etc/logrotate.d/rsyslog 的轮转块内加：su root root
```

本次选择收紧目录权限为主，同时在轮转块内保留 `su root root` 作为双保险。

### 6.4 校验配置并重启服务

```bash
sudo logrotate -d /etc/logrotate.d/rsyslog
sudo systemctl restart rsyslog
```

`-d` 为 dry-run 模拟测试。本次收紧 `/var/log` 权限后重新执行，权限告警消失，输出无 `error:`，配置校验通过。

收紧后需确认日志仍在正常写入，验证 rsyslog 未被权限挡住：

```bash
sudo systemctl status rsyslog
sudo tail -n 5 /var/log/syslog
sudo tail -n 5 /var/log/kern.log
```

## 七、遗留事项：定位循环报错源头

日志体积限制只是「止血绷带」，不解决内核刷屏根源，故障仍会复发。

正常进入系统后实时观察内核重复报错：

```bash
journalctl -k -f
```

重点排查方向：

- USB 设备反复枚举 / 掉线
- ACPI 电源管理报错
- 网卡驱动异常
- 虚拟机 / 硬件兼容问题
- 某服务陷入错误循环

定位到重复刷屏的那条报错后，再针对驱动、设备或服务做根治处理。

## 八、本次排错要点总结

1. 统计根分区大小必须 `du -x` 不跨文件系统，且加 `sudo` 保证权限完整。
2. 根分区满会连锁导致 `sudo` 卡死、开机服务串行失败，不是单一服务自身故障。
3. 运行中超大日志只能截断（`>`），不能直接 `rm`，否则句柄不释放、空间不回收。
4. journald 与 rsyslog 是两套体系，必须分别配置容量上限。
5. `df` 显示占用高但 `du` 统计偏小，优先查 `lsof +L1`（已删除未释放）、挂载点遮挡旧数据、文件系统损坏。
6. 日志上限配置标准：journald 总上限 500M；rsyslog 单文件 100M、保留 4 份。
7. logrotate 报 `insecure permissions` 的治本方式是把 `/var/log` 收紧为 `root:root`、`0755`，收紧后用 `find /var/log -type d -perm /022` 确认无残留可写目录，并留意 rsyslog 是否被权限挡住。
8. 修复后必须回看内核刷屏源头，否则日志会再次撑爆根分区。

> （注：部分内容由豆包 AI 生成）