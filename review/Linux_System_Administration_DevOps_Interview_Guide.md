# Linux System Administration & DevOps Interview Guide

## Comprehensive Interview Questions, Answers, Practical Commands, and Real-World Production Scenarios

> **Audience:** Linux System Administrators, DevOps Engineers, Infrastructure Engineers, Platform Engineers, and Senior Systems Engineers  
> **Level:** Beginner to Senior / Expert  
> **Focus:** Enterprise Linux operations, Ubuntu/RHEL/Rocky Linux, troubleshooting, systemd, networking, storage, security, performance, automation, and production incident response  
> **Command note:** Examples are operational templates. Validate paths, service names, package names, and options against your distribution and release before running them in production. Commands that change disks, filesystems, firewall rules, boot settings, or production services require a change plan and backup.

---

# Table of Contents

1. Linux Fundamentals and Architecture
2. Linux Distributions, Kernel, and Boot Process
3. Filesystem Hierarchy and File Management
4. Users, Groups, Permissions, and ACLs
5. Processes, Signals, Jobs, and Resource Limits
6. systemd, Services, and Boot Management
7. Package Management and Repositories
8. Disk, Partitions, LVM, RAID, and Filesystems
9. Mounts, `/etc/fstab`, Swap, and Storage Troubleshooting
10. Networking Fundamentals and Troubleshooting
11. DNS, Name Resolution, and Time Synchronization
12. SSH and Remote Administration
13. Firewall, SELinux, AppArmor, and Host Security
14. Logs, journald, and Log Rotation
15. CPU, Memory, Load, and Performance Troubleshooting
16. Kernel, Modules, sysctl, and System Tuning
17. Backup, Restore, and Disaster Recovery
18. Bash and Operational Scripting
19. Containers and Linux Host Operations
20. Monitoring and Observability
21. High Availability, Capacity, and Production Operations
22. Senior / Expert-Level Questions
23. Troubleshooting Methodology and Commands
24. Real-World Production Scenarios
25. Security and Operational Best Practices
26. Quick Reference
27. Interview Checklist and Answering Framework

---

# 1. Linux Fundamentals and Architecture

### Q1. What is Linux?

Linux is an open-source, Unix-like operating-system kernel. A complete Linux operating system normally combines the kernel with user-space tools, libraries, services, package management, and applications supplied by a distribution.

### Q2. What is the difference between the Linux kernel and a Linux distribution?

- **Kernel:** Manages CPU scheduling, memory, devices, filesystems, networking, and system calls.
- **Distribution:** Packages the kernel with user-space tools, libraries, package repositories, installers, defaults, and support lifecycle.

Examples of distributions include Ubuntu Server, Debian, Red Hat Enterprise Linux, Rocky Linux, and SUSE Linux Enterprise Server.

### Q3. What are the main responsibilities of the kernel?

- Process scheduling.
- Virtual memory management.
- Device and driver management.
- System-call interface.
- Filesystem support.
- Network stack.
- Security and access-control mechanisms.
- Inter-process communication.

### Q4. What is user space versus kernel space?

Kernel space runs privileged kernel code. User space runs ordinary processes with restricted privileges. Applications request kernel services through system calls rather than directly accessing privileged kernel functionality.

### Q5. What is a shell?

A shell is a command interpreter that accepts commands, expands variables and patterns, handles redirection and pipelines, and starts programs. Bash is a common shell, but other shells include Zsh, Dash, and KornShell.

### Q6. What is the difference between a terminal and a shell?

A terminal is an interface for text input and output. A shell is the program interpreting commands inside that interface. A terminal emulator can run Bash, Zsh, or another shell.

### Q7. What is a process?

A process is an executing instance of a program, with its own process identifier (PID), virtual address space, credentials, file descriptors, and execution state.

### Q8. What is a thread?

A thread is an execution path within a process. Threads in the same process typically share its address space and many resources, while each thread has its own execution context and stack.

### Q9. What is PID 1?

PID 1 is the first user-space process started by the kernel. On most modern server distributions it is `systemd`, which initializes the system, starts services, and acts as the service manager. In containers, PID 1 may be an application or a minimal init process.

### Q10. What is an inode?

An inode stores filesystem metadata about a file, such as ownership, permissions, timestamps, size, and data-block references. A filename is a directory entry that maps a name to an inode.

### Q11. What is the difference between a hard link and a symbolic link?

| Hard link | Symbolic link |
|---|---|
| Another directory entry for the same inode | A separate file containing a path reference |
| Normally cannot cross filesystems | Can cross filesystems |
| Usually cannot link directories | Can point to directories |
| Remains valid if another filename is removed | Can become dangling if its target disappears |

Commands:

```bash
ln /data/file.txt /data/file-hardlink.txt
ln -s /data/file.txt /data/file-symlink.txt
ls -li /data/file*
```

### Q12. What is the difference between a 32-bit and 64-bit operating system?

A 64-bit architecture supports a larger address space and wider registers and instructions. The practical memory limit depends on the CPU, kernel, hardware, and operating-system configuration.

### Q13. What is an environment variable?

An environment variable is a named value passed to a process through its execution environment.

```bash
export APP_ENV=production
echo "$APP_ENV"
env | sort
```

### Q14. What is the difference between `PATH` and `LD_LIBRARY_PATH`?

- `PATH` helps the shell locate executable commands.
- `LD_LIBRARY_PATH` can influence the dynamic linker when locating shared libraries.

Avoid globally changing `LD_LIBRARY_PATH` without understanding the impact; it can cause applications to load incompatible libraries.

### Q15. What is the difference between a reboot and a shutdown?

`reboot` restarts the operating system. `poweroff` or `shutdown -h` requests a system shutdown. In production, coordinate with workload owners and use the approved maintenance procedure.

---

# 2. Linux Distributions, Kernel, and Boot Process

### Q16. How do you identify the Linux distribution and version?

```bash
cat /etc/os-release
hostnamectl
uname -a
```

`/etc/os-release` is usually the most portable distribution identification file.

### Q17. How do you check the running kernel version?

```bash
uname -r
uname -a
```

### Q18. Explain the Linux boot process.

A simplified boot sequence:

1. Firmware (BIOS/UEFI) initializes hardware.
2. Firmware selects a boot device.
3. Bootloader (commonly GRUB) loads the kernel and initramfs.
4. Kernel initializes memory, CPU, and device drivers.
5. Kernel mounts the initial root filesystem from initramfs.
6. The real root filesystem is located and mounted.
7. The kernel starts PID 1.
8. systemd starts units and reaches the configured target.
9. Login services and application services become available.

### Q19. What is GRUB?

GRUB is a bootloader commonly used by Linux distributions. It loads the kernel and initramfs and can provide a menu for selecting kernel versions or boot entries.

### Q20. What is initramfs?

An initial RAM filesystem loaded during boot. It contains tools and drivers needed to locate and mount the real root filesystem, especially when storage or filesystem drivers are not built directly into the kernel.

### Q21. How do you inspect boot messages?

```bash
dmesg -T | less
journalctl -b
journalctl -b -p warning
```

### Q22. How do you list installed kernels?

Distribution-specific commands differ.

Ubuntu/Debian:

```bash
dpkg -l 'linux-image*'
```

RHEL/Rocky:

```bash
rpm -qa 'kernel*'
```

### Q23. How do you change the default systemd boot target?

```bash
systemctl get-default
sudo systemctl set-default multi-user.target
```

For a graphical server:

```bash
sudo systemctl set-default graphical.target
```

Do not change a server's default target without confirming the intended operating mode.

### Q24. What is the difference between `rescue.target` and `emergency.target`?

`rescue.target` starts a minimal environment with essential services and a maintenance shell. `emergency.target` is more minimal and is used for severe recovery situations, often with fewer filesystems or services available.

### Q25. How do you inspect the current boot target?

```bash
systemctl get-default
systemctl list-units --type=target
systemctl status
```

---

# 3. Filesystem Hierarchy and File Management

### Q26. Explain important Linux directories.

| Directory | Purpose |
|---|---|
| `/` | Filesystem root |
| `/etc` | System configuration |
| `/var` | Variable data such as logs, spool, and application state |
| `/var/log` | Log files |
| `/home` | User home directories |
| `/root` | Root user's home |
| `/tmp` | Temporary files |
| `/usr` | Most user-space programs, libraries, and shared data |
| `/opt` | Optional or third-party application software |
| `/boot` | Kernel, initramfs, and bootloader-related files |
| `/dev` | Device nodes |
| `/proc` | Process and kernel information pseudo-filesystem |
| `/sys` | Kernel device and subsystem information |
| `/run` | Runtime state since boot |
| `/mnt` | Conventional temporary mount point |
| `/media` | Conventional removable-media mount points |

### Q27. How do you find large files?

```bash
sudo find / -xdev -type f -size +1G -printf '%s %p\n' 2>/dev/null \
  | sort -nr | head -20
```

`-xdev` prevents crossing filesystem boundaries. Remove it only when you intentionally want to search mounted filesystems too.

### Q28. How do you find files modified in the last 24 hours?

```bash
find /var/log -type f -mmin -1440 -ls
```

### Q29. What is the difference between `du` and `df`?

- `df` reports filesystem-level space usage.
- `du` estimates space used by files and directories.

```bash
df -hT
du -sh /var/log
du -xhd1 /var 2>/dev/null | sort -h
```

A mismatch can occur because deleted files may still be held open by processes, filesystem metadata/reserved blocks, sparse files, or mount boundaries.

### Q30. How do you find files by name?

```bash
find /etc -type f -name '*.conf'
find /var -type f -iname '*error*'
```

### Q31. How do you search file contents?

```bash
grep -Rni --include='*.conf' 'listen' /etc
```

For large trees, exclude virtual or mounted filesystems as appropriate.

### Q32. What is the difference between `cp`, `mv`, and `rsync`?

- `cp` copies files and directories.
- `mv` renames or moves paths.
- `rsync` synchronizes files and can efficiently transfer only changed data.

Example:

```bash
rsync -aHAX --numeric-ids /source/ /backup/source/
```

Preserve ownership, ACLs, and extended attributes only when required and supported by the destination filesystem.

### Q33. How do you inspect file types?

```bash
file /path/to/file
stat /path/to/file
```

### Q34. What is a file descriptor?

A file descriptor is a process-specific integer referring to an open file, socket, pipe, or other I/O resource. Standard descriptors are 0 (stdin), 1 (stdout), and 2 (stderr).

### Q35. What is the difference between stdout and stderr?

- stdout (file descriptor 1) carries normal output.
- stderr (file descriptor 2) carries diagnostic/error output.

```bash
command >output.log 2>error.log
command >all.log 2>&1
```

### Q36. What is a pipe?

A pipe sends the stdout of one command to the stdin of another.

```bash
ps aux | grep nginx
journalctl -u nginx | grep -i error
```

### Q37. Explain common redirections.

```bash
command > file       # overwrite stdout
command >> file      # append stdout
command 2> file      # overwrite stderr
command >/dev/null   # discard stdout
command 2>&1         # send stderr to current stdout destination
```

Order matters when combining redirections.

---

# 4. Users, Groups, Permissions, and ACLs

### Q38. How do you create a user?

```bash
sudo useradd -m -s /bin/bash deploy
sudo passwd deploy
id deploy
```

On Debian/Ubuntu, `adduser` is also commonly available as an interactive wrapper.

### Q39. How do you create a group and add a user?

```bash
sudo groupadd appops
sudo usermod -aG appops deploy
id deploy
```

The `-a` option is important with `-G`; without it, supplementary group membership may be replaced.

### Q40. What do the permission bits mean?

Linux permissions apply to owner, group, and others:

- `r`: read
- `w`: write
- `x`: execute for files; traverse/search for directories

Example:

```text
-rwxr-x---
```

Owner has read/write/execute, group has read/execute, and others have no permissions.

### Q41. How does numeric permission notation work?

Values are:

- read = 4
- write = 2
- execute = 1

Examples:

```bash
chmod 755 script.sh
chmod 640 app.conf
chmod 700 /root/private
```

### Q42. What is the difference between `chmod` and `chown`?

- `chmod` changes permissions.
- `chown` changes ownership.

```bash
sudo chown deploy:appops /opt/myapp
sudo chmod 0750 /opt/myapp
```

### Q43. What is the setuid bit?

For an executable file, setuid causes the process to run with the file owner's effective user ID, subject to OS and filesystem rules. It is security-sensitive and should be tightly controlled.

```bash
chmod u+s program
find / -xdev -type f -perm -4000 -ls 2>/dev/null
```

### Q44. What is the setgid bit?

On executable files it affects the effective group ID. On directories, new files generally inherit the directory's group, which is useful for shared team directories.

```bash
chmod 2770 /srv/shared
```

### Q45. What is the sticky bit?

On shared directories, it restricts deletion/renaming so users generally can remove only their own entries or entries they are privileged to manage.

```bash
chmod 1777 /tmp
```

### Q46. What are ACLs?

Access Control Lists provide permissions beyond the traditional owner/group/other model.

```bash
getfacl /srv/shared
setfacl -m u:deploy:rwx /srv/shared
setfacl -m g:appops:rx /srv/shared
```

### Q47. How do you set a default ACL?

```bash
setfacl -m d:g:appops:rwx /srv/shared
```

Default ACLs influence permissions on newly created objects beneath the directory, subject to mode masks and application behavior.

### Q48. What is umask?

`umask` removes permission bits from default permissions when new files and directories are created.

```bash
umask
umask 027
```

Typical base modes are 666 for files and 777 for directories, before umask and application-specific behavior.

### Q49. How do you lock and unlock a user account?

```bash
sudo passwd -l deploy
sudo passwd -u deploy
```

Locking a password does not necessarily disable every authentication mechanism, such as SSH keys. Review account expiration, shell, SSH policy, and active sessions as required.

### Q50. How do you check password aging?

```bash
chage -l deploy
sudo chage -M 90 deploy
```

Apply password-aging policy according to the organization's identity and security standards.

---

# 5. Processes, Signals, Jobs, and Resource Limits

### Q51. How do you list processes?

```bash
ps aux
ps -ef
top
htop
```

### Q52. How do you find a process by name?

```bash
pgrep -a nginx
ps -ef | grep '[n]ginx'
```

### Q53. What is the difference between PID and PPID?

PID is a process identifier. PPID is the parent process identifier.

```bash
ps -o pid,ppid,user,stat,cmd -p 1234
```

### Q54. What are common process states?

Common states include:

- `R`: Running or runnable.
- `S`: Interruptible sleep.
- `D`: Uninterruptible sleep, often waiting on I/O.
- `T`: Stopped or traced.
- `Z`: Zombie; process has exited but its parent has not collected its status.

### Q55. What is a zombie process?

A zombie is an exited process whose termination status has not yet been collected by its parent. It does not consume normal execution resources like a running process, but many zombies can indicate a parent-process problem.

### Q56. What is a D-state process?

A process in uninterruptible sleep is usually waiting for a kernel operation, commonly storage I/O. It may not respond to ordinary signals until the wait completes. Investigate storage, filesystem, device, and kernel logs.

### Q57. How do you terminate a process?

```bash
kill -TERM 1234
kill -KILL 1234
pkill -TERM -f 'myapp'
```

Prefer `TERM` first to allow graceful shutdown. `KILL` cannot be caught or handled and should be a last resort.

### Q58. What is the difference between SIGTERM and SIGKILL?

- SIGTERM (15) requests graceful termination.
- SIGKILL (9) forces termination and cannot be caught, blocked, or ignored.

### Q59. What is `nice` and `renice`?

They influence CPU scheduling priority through the nice value. Higher nice values generally mean lower scheduling priority.

```bash
nice -n 10 command
sudo renice 5 -p 1234
```

### Q60. What is load average?

Load average represents the average number of tasks running or waiting for CPU, plus tasks in uninterruptible sleep, over 1, 5, and 15 minutes. It is not simply CPU utilization.

```bash
uptime
cat /proc/loadavg
```

Interpret load relative to CPU count and workload characteristics.

### Q61. How do you check CPU count?

```bash
nproc
lscpu
```

### Q62. What are background and foreground jobs?

A foreground job occupies the shell until it finishes. A background job runs without holding the shell foreground.

```bash
long_command &
jobs -l
fg %1
bg %1
```

### Q63. What is `nohup`?

`nohup` makes a command ignore SIGHUP, commonly allowing it to continue after the terminal closes. For production services, use systemd rather than relying on `nohup`.

### Q64. What are `ulimit` and resource limits?

They control per-process or per-user limits such as open files, process count, and core file size.

```bash
ulimit -a
ulimit -n
cat /proc/1234/limits
```

Systemd services can have limits such as `LimitNOFILE=`.

### Q65. How do you inspect open files?

```bash
lsof -p 1234
lsof -i :8080
sudo lsof +L1
```

`lsof +L1` helps identify open files that have been deleted but are still held by processes.

---

# 6. systemd, Services, and Boot Management

### Q66. What is systemd?

systemd is a system and service manager used by many modern Linux distributions. It manages units such as services, sockets, timers, mounts, and targets.

### Q67. How do you check a service?

```bash
systemctl status nginx
systemctl is-active nginx
systemctl is-enabled nginx
```

### Q68. How do you start, stop, restart, and reload a service?

```bash
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
```

Reload is supported only when the service implements it.

### Q69. What is the difference between `start` and `enable`?

- `start` activates a service now.
- `enable` configures it to start automatically during boot.

```bash
sudo systemctl enable --now nginx
```

### Q70. What is the difference between `restart` and `reload`?

`restart` stops and starts the service. `reload` asks the service to re-read configuration without a full stop/start, if supported.

### Q71. How do you inspect service logs?

```bash
journalctl -u nginx
journalctl -u nginx -f
journalctl -u nginx --since "1 hour ago"
journalctl -u nginx -p err
```

### Q72. How do you list failed services?

```bash
systemctl --failed
```

### Q73. How do you inspect unit dependencies?

```bash
systemctl list-dependencies nginx
systemctl show nginx
systemctl cat nginx
```

### Q74. What is a systemd unit file?

A unit file defines a managed resource and its behavior. A service unit may define execution command, user, group, restart policy, dependencies, and security settings.

Example:

```ini
[Unit]
Description=Example Application
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/bin/start
Restart=on-failure
RestartSec=5
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
```

Install under `/etc/systemd/system/myapp.service`, then:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp
sudo systemctl status myapp
```

### Q75. What does `systemctl daemon-reload` do?

It makes systemd reload unit definitions from disk. It does not itself restart a running service.

### Q76. What is a systemd timer?

A timer unit schedules another unit, often as a replacement for cron when systemd integration and logging are useful.

### Q77. How do you inspect boot time?

```bash
systemd-analyze
systemd-analyze blame
systemd-analyze critical-chain
```

`blame` shows time spent in units but does not always identify the true cause of boot delay because services may start in parallel.

---

# 7. Package Management and Repositories

### Q78. What is the difference between APT and DNF?

APT is commonly used on Debian/Ubuntu. DNF is commonly used on modern RHEL-family systems. They manage packages and repository metadata but use different package formats and repository configuration.

### Q79. How do you update Ubuntu packages?

```bash
sudo apt update
sudo apt list --upgradable
sudo apt upgrade
```

`apt update` refreshes package metadata; `apt upgrade` applies available upgrades.

### Q80. How do you update Rocky/RHEL packages?

```bash
sudo dnf check-update
sudo dnf upgrade
```

Review production changes, kernel updates, and required reboot conditions before applying them.

### Q81. How do you install and remove packages?

Ubuntu/Debian:

```bash
sudo apt install nginx
sudo apt remove nginx
sudo apt purge nginx
```

RHEL/Rocky:

```bash
sudo dnf install nginx
sudo dnf remove nginx
```

### Q82. How do you check which package owns a file?

Debian/Ubuntu:

```bash
dpkg -S /usr/sbin/nginx
```

RHEL/Rocky:

```bash
rpm -qf /usr/sbin/nginx
```

### Q83. How do you list installed packages?

```bash
dpkg -l
rpm -qa
```

### Q84. How do you inspect package details?

```bash
apt show nginx
dnf info nginx
rpm -qi nginx
dpkg -s nginx
```

### Q85. How do you inspect enabled repositories?

```bash
apt-cache policy
apt-cache policy nginx
dnf repolist --enabled
```

### Q86. What is a repository?

A repository is a source of package metadata and packages. Enterprise systems often use internal mirrors or artifact repositories to control package availability, versions, and provenance.

### Q87. Why should production package versions be controlled?

Unplanned upgrades can introduce compatibility changes, regressions, or security-policy differences. Use approved repositories, maintenance windows, version pinning where appropriate, and staged rollout.

---

# 8. Disk, Partitions, LVM, RAID, and Filesystems

### Q88. How do you inspect disks and block devices?

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,UUID
sudo fdisk -l
blkid
```

### Q89. What is a partition table?

A partition table describes partitions on a disk. Common formats are MBR and GPT. GPT supports modern large-disk layouts and is normally preferred for new deployments.

### Q90. What is the difference between a partition and a filesystem?

A partition is a region of a block device. A filesystem organizes files and directories within a block device or logical volume. A partition can exist without a filesystem.

### Q91. What is LVM?

Logical Volume Manager provides a flexible storage abstraction:

- Physical Volume (PV): disk or partition initialized for LVM.
- Volume Group (VG): pool of physical extents.
- Logical Volume (LV): virtual block device allocated from a VG.

### Q92. Explain the LVM workflow.

```bash
sudo pvcreate /dev/sdb
sudo vgcreate vg_data /dev/sdb
sudo lvcreate -n lv_app -L 50G vg_data
sudo mkfs.xfs /dev/vg_data/lv_app
sudo mkdir -p /data/app
sudo mount /dev/vg_data/lv_app /data/app
```

These commands create and format storage. Confirm the device identity and that it contains no required data before running them.

### Q93. How do you extend an LVM logical volume?

Example for an XFS filesystem:

```bash
sudo lvextend -L +20G /dev/vg_data/lv_app
sudo xfs_growfs /data/app
```

Example for ext4:

```bash
sudo lvextend -L +20G /dev/vg_data/lv_app
sudo resize2fs /dev/vg_data/lv_app
```

Confirm filesystem type and supported online-resize behavior first.

### Q94. How do you inspect LVM?

```bash
pvs
vgs
lvs
sudo pvdisplay
sudo vgdisplay
sudo lvdisplay
```

### Q95. What is RAID?

RAID combines multiple disks for performance, redundancy, or both. Common levels include RAID 0, 1, 5, 6, and 10. RAID is not a backup.

### Q96. What is the difference between RAID 1 and RAID 10?

- RAID 1 mirrors data between disks.
- RAID 10 combines mirroring and striping and typically requires at least four disks.

Both can tolerate some disk failures, but exact fault tolerance depends on which disks fail.

### Q97. How do you inspect software RAID?

```bash
cat /proc/mdstat
sudo mdadm --detail /dev/md0
```

### Q98. What is the difference between ext4 and XFS?

Both are mature Linux filesystems. ext4 is widely used and supports online growth in common configurations. XFS is designed for scalability and high-throughput workloads and supports online growth, but does not support shrinking. Choose based on workload, operational requirements, and distribution guidance.

### Q99. Can you shrink XFS?

XFS does not support shrinking. A smaller XFS filesystem generally requires backup, recreation at the desired size, and restore.

### Q100. How do you check filesystem health?

Tools depend on filesystem type and whether it is mounted. For ext filesystems, `e2fsck` is commonly used, usually on an unmounted filesystem. XFS uses `xfs_repair`, normally on an unmounted filesystem. Never run repair tools casually on a mounted production filesystem.

---

# 9. Mounts, `/etc/fstab`, Swap, and Storage Troubleshooting

### Q101. What is a mount point?

A mount point is a directory where a filesystem is attached into the Linux directory tree.

### Q102. How do you mount a filesystem?

```bash
sudo mount /dev/sdb1 /data
findmnt /data
df -hT /data
```

### Q103. What is `/etc/fstab`?

It defines filesystems and mount options that should be mounted automatically, commonly at boot.

Example:

```fstab
UUID=1111-2222  /data  xfs  defaults,nofail  0  0
```

Use the actual filesystem UUID from `blkid`. Validate with `findmnt --verify` and test with `mount -a` during a maintenance window.

### Q104. Why use UUID instead of `/dev/sdb1` in fstab?

Device names can change depending on discovery order. UUIDs provide a more stable filesystem identifier.

### Q105. What does `nofail` do?

It allows boot to continue if the specified filesystem is unavailable, depending on mount configuration. It is useful for non-critical data mounts but can hide a missing required filesystem if used carelessly.

### Q106. How do you check mounted filesystems?

```bash
findmnt
mount
df -hT
```

### Q107. What is swap?

Swap is disk-backed memory used to store pages not currently kept in RAM. It can provide a buffer under memory pressure but is much slower than RAM and does not replace sufficient physical memory.

### Q108. How do you check swap?

```bash
swapon --show
free -h
cat /proc/swaps
```

### Q109. How do you create a swap file?

Example only; confirm available disk space and organizational policy:

```bash
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

Add a validated fstab entry if persistence is required.

### Q110. `df` shows a full filesystem but `du` does not. Why?

Common causes:

- Deleted files still open by a process.
- Filesystem reserved blocks.
- Hidden data beneath a mount point.
- Snapshot or copy-on-write usage.
- Filesystem metadata.
- Sparse-file accounting differences.

Investigate:

```bash
df -hT
sudo lsof +L1
sudo du -xhd1 /var 2>/dev/null | sort -h
findmnt
```

---

# 10. Networking Fundamentals and Troubleshooting

### Q111. How do you inspect IP addresses?

```bash
ip address
ip -br address
```

### Q112. How do you inspect routes?

```bash
ip route
ip route get 10.10.10.20
```

### Q113. How do you inspect listening ports?

```bash
ss -tulpn
ss -lntp
```

Root privileges may be needed to display process names for all sockets.

### Q114. What is the difference between TCP and UDP?

TCP is connection-oriented and provides ordered, reliable byte-stream delivery. UDP is connectionless and does not provide the same delivery guarantees, making it useful for latency-sensitive or application-managed protocols.

### Q115. What is the TCP three-way handshake?

1. Client sends SYN.
2. Server responds with SYN-ACK.
3. Client sends ACK.

This establishes the TCP connection.

### Q116. How do you test port connectivity?

```bash
nc -vz server01 443
timeout 5 bash -c '</dev/tcp/server01/443'
```

A successful TCP connection does not prove that the application protocol is healthy.

### Q117. How do you capture network traffic?

```bash
sudo tcpdump -ni any host 10.10.10.20
sudo tcpdump -ni eth0 port 443
```

Use narrow filters and approved capture windows. Packet captures may contain sensitive data.

### Q118. How do you inspect network interface statistics?

```bash
ip -s link
ethtool eth0
```

Check errors, drops, speed, duplex, and link state.

### Q119. What is MTU?

Maximum Transmission Unit is the maximum packet payload size supported at a network layer on an interface. MTU mismatches can cause fragmentation or connectivity problems, especially across tunnels and overlays.

### Q120. How do you diagnose packet loss?

```bash
ping -c 10 10.10.10.20
mtr -rw 10.10.10.20
ip -s link
ss -s
```

ICMP may be filtered or rate-limited. Correlate results with application-level tests and network-device telemetry.

### Q121. What is a default gateway?

A router used to forward traffic for destinations not covered by more specific routes in the local routing table.

### Q122. How do you identify which process uses a port?

```bash
sudo ss -lntp
sudo lsof -iTCP:8080 -sTCP:LISTEN
```

---

# 11. DNS, Name Resolution, and Time Synchronization

### Q123. How does Linux resolve hostnames?

Name resolution can involve `/etc/hosts`, DNS, NSS configuration in `/etc/nsswitch.conf`, and system resolver services such as `systemd-resolved`, depending on the distribution.

### Q124. How do you inspect DNS configuration?

```bash
cat /etc/resolv.conf
cat /etc/nsswitch.conf
resolvectl status
```

`resolvectl` is available on systems using systemd-resolved.

### Q125. How do you test DNS resolution?

```bash
getent hosts example.com
dig example.com
nslookup example.com
```

`getent` follows the system's configured name-service resolution path.

### Q126. What is the difference between `dig` and `getent hosts`?

`dig` queries DNS directly according to its options. `getent hosts` uses the system Name Service Switch configuration, which may consult `/etc/hosts` and other sources before DNS.

### Q127. How do you troubleshoot DNS failure?

1. Check whether the hostname is correct.
2. Check `/etc/hosts`.
3. Inspect `/etc/resolv.conf` and resolver status.
4. Query the configured DNS server.
5. Test another known hostname.
6. Check routing and firewall access to DNS.
7. Check search domains and split-DNS rules.
8. Compare resolution from another host on the same network.

Commands:

```bash
getent hosts repo.example.com
dig repo.example.com
dig @10.10.10.10 repo.example.com
```

### Q128. Why is time synchronization important?

Incorrect time can break TLS validation, Kerberos, distributed databases, log correlation, certificates, and cluster coordination.

### Q129. How do you check system time and synchronization?

```bash
timedatectl
timedatectl timesync-status
chronyc tracking
chronyc sources -v
```

Use the commands supported by the installed time service.

### Q130. What is NTP/Chrony?

NTP is a protocol for clock synchronization. Chrony is a commonly used implementation that can synchronize system clocks with configured time sources.

### Q131. How do you check the Chrony service?

```bash
systemctl status chronyd
chronyc tracking
chronyc sources -v
```

On some distributions the service is named `chrony`.

---

# 12. SSH and Remote Administration

### Q132. What is SSH?

SSH is a protocol for secure remote login, command execution, tunneling, and file transfer over an encrypted connection.

### Q133. How do you generate an SSH key?

```bash
ssh-keygen -t ed25519 -C "automation-access"
```

Protect the private key and distribute the public key through an approved process.

### Q134. How do you copy a public key to a server?

```bash
ssh-copy-id automation@server01
```

### Q135. How do you troubleshoot SSH connection failures?

```bash
ssh -vvv automation@server01
nc -vz server01 22
```

On the server:

```bash
sudo systemctl status sshd
sudo journalctl -u sshd --since "30 minutes ago"
```

Check the correct service name for the distribution.

### Q136. What are common SSH hardening settings?

Examples include:

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AllowGroups ssh-admins
MaxAuthTries 4
```

Do not apply these blindly. Confirm key access, emergency access, identity integration, and console access before changing SSH policy. Validate configuration with `sshd -t` before reload.

### Q137. What is SSH port forwarding?

- Local forwarding: exposes a remote service through a local port.
- Remote forwarding: exposes a local service through a remote host.
- Dynamic forwarding: creates a SOCKS proxy.

Example local forwarding:

```bash
ssh -L 8443:internal.example.com:443 user@bastion
```

### Q138. What is the difference between SCP and SFTP?

Both transfer files over SSH. SFTP provides an interactive and protocol-based file-transfer interface. Modern OpenSSH `scp` uses SFTP by default in current versions, although behavior can vary with options and versions.

---

# 13. Firewall, SELinux, AppArmor, and Host Security

### Q139. What is a host firewall?

A host firewall filters network traffic entering, leaving, or passing through the system. Linux commonly uses nftables infrastructure, with tools such as firewalld or UFW managing policy.

### Q140. How do you inspect firewalld?

```bash
sudo firewall-cmd --state
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
```

### Q141. How do you open a port with firewalld?

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --list-ports
```

Confirm the correct zone and source restrictions. Opening a port globally may be inappropriate for production.

### Q142. How do you inspect UFW?

```bash
sudo ufw status verbose
```

### Q143. What is SELinux?

SELinux is a mandatory access-control system that enforces security policy using labels and rules, in addition to traditional Unix permissions.

### Q144. How do you check SELinux status?

```bash
getenforce
sestatus
```

### Q145. What are SELinux modes?

- Enforcing: policy is enforced.
- Permissive: policy violations are logged but not blocked.
- Disabled: SELinux is not enforcing and may not be active.

Do not disable SELinux as a routine troubleshooting shortcut.

### Q146. How do you inspect SELinux denials?

```bash
sudo ausearch -m AVC -ts recent
sudo journalctl | grep -i 'avc:'
```

Where installed, `sealert` can provide additional analysis.

### Q147. What are SELinux contexts?

SELinux labels identify the security context of processes, files, ports, and other objects. A service may fail to access a file even when Unix permissions appear correct because the SELinux context is incorrect.

### Q148. How do you restore default SELinux file contexts?

```bash
sudo restorecon -Rv /var/www
```

Use `semanage fcontext` to define persistent custom mappings when required, then apply `restorecon`.

### Q149. What is AppArmor?

AppArmor is a Linux security module that applies per-program access-control profiles. It is commonly enabled by default on Ubuntu.

### Q150. How do you inspect AppArmor?

```bash
sudo aa-status
sudo journalctl -k | grep -i apparmor
```

### Q151. What is the principle of least privilege?

Users, processes, and services should receive only the permissions needed for their intended work. This limits the impact of mistakes and compromise.

---

# 14. Logs, journald, and Log Rotation

### Q152. Where are Linux logs stored?

Common locations include `/var/log`, while systemd systems also maintain a journal accessible through `journalctl`. Application-specific locations vary.

### Q153. How do you inspect logs with journalctl?

```bash
journalctl -b
journalctl -p err
journalctl -u sshd
journalctl --since "2026-12-01 10:00:00"
journalctl -f
```

### Q154. How do you view logs for the previous boot?

```bash
journalctl --list-boots
journalctl -b -1
```

Persistent journal storage must be configured if logs are expected to survive reboot.

### Q155. What is log rotation?

Log rotation archives, compresses, renames, and removes old logs according to configured policies. `logrotate` is commonly used for traditional log files.

### Q156. How do you inspect logrotate configuration?

```bash
cat /etc/logrotate.conf
ls -l /etc/logrotate.d/
```

### Q157. How do you test logrotate?

```bash
sudo logrotate -d /etc/logrotate.conf
```

Debug mode reports what would happen without performing normal rotation. Use forced rotation only when you understand its impact.

### Q158. A log file was deleted but disk space did not return. Why?

A process may still hold the deleted file open. Identify it with:

```bash
sudo lsof +L1
```

Restart or signal the owning application using its supported log-reopen procedure. Do not kill processes blindly.

---

# 15. CPU, Memory, Load, and Performance Troubleshooting

### Q159. How do you check CPU utilization?

```bash
top
mpstat -P ALL 1
vmstat 1
```

`mpstat` is commonly provided by the `sysstat` package.

### Q160. How do you identify a high-CPU process?

```bash
ps -eo pid,ppid,user,comm,%cpu,%mem --sort=-%cpu | head
top
```

### Q161. How do you check memory usage?

```bash
free -h
cat /proc/meminfo
vmstat 1
```

### Q162. What is the difference between free memory and available memory?

Linux uses otherwise unused RAM for caches and buffers. `MemAvailable` estimates memory that can be made available to applications without swapping heavily. It is generally more useful than the raw `free` value.

### Q163. What is page cache?

The kernel uses RAM to cache filesystem data and metadata to improve I/O performance. Much of this cache can be reclaimed when applications need memory.

### Q164. What is swap thrashing?

It occurs when the system spends excessive time moving memory pages between RAM and swap, severely reducing application performance.

### Q165. How do you detect memory pressure?

```bash
free -h
vmstat 1
sar -W 1 5
journalctl -k | grep -i -E 'oom|out of memory'
```

### Q166. What is the OOM killer?

The kernel's out-of-memory mechanism may terminate processes when memory cannot be allocated safely. Inspect kernel logs and memory/cgroup limits to identify the cause.

### Q167. How do you identify disk I/O bottlenecks?

```bash
iostat -xz 1
iotop
vmstat 1
```

These tools may require the `sysstat` and `iotop` packages. High I/O wait alone does not identify the root cause; inspect device latency, queue depth, workload, and storage telemetry.

### Q168. What does `%wa` mean in top?

It represents CPU time spent waiting for I/O completion. It is a clue, not proof that a particular disk is faulty.

### Q169. What is context switching?

The kernel switches CPU execution from one task/thread to another. Excessive context switching can add overhead, but normal context switching is expected.

### Q170. How do you inspect system load and uptime?

```bash
uptime
w
cat /proc/loadavg
```

### Q171. What is PSI (Pressure Stall Information)?

PSI exposes time that tasks are stalled due to CPU, memory, or I/O resource pressure. It can help identify contention that ordinary utilization metrics may not show.

```bash
cat /proc/pressure/cpu
cat /proc/pressure/memory
cat /proc/pressure/io
```

---

# 16. Kernel, Modules, sysctl, and System Tuning

### Q172. How do you list loaded kernel modules?

```bash
lsmod
```

### Q173. How do you inspect a kernel module?

```bash
modinfo module_name
```

### Q174. How do you load or unload a module?

```bash
sudo modprobe module_name
sudo modprobe -r module_name
```

Unloading a module that is in use can disrupt devices or services.

### Q175. What is sysctl?

`sysctl` reads and changes kernel parameters exposed through `/proc/sys`.

```bash
sysctl net.ipv4.ip_forward
sudo sysctl -w net.ipv4.ip_forward=1
```

Runtime changes may not survive reboot.

### Q176. How do you make sysctl changes persistent?

Create a file under `/etc/sysctl.d/`:

```bash
sudo tee /etc/sysctl.d/99-custom.conf >/dev/null <<'EOF'
net.ipv4.ip_forward = 1
EOF

sudo sysctl --system
```

Validate the security and networking impact before applying.

### Q177. What is the difference between runtime and persistent kernel settings?

Runtime settings affect the currently running kernel. Persistent settings are loaded during boot or when the configuration is re-applied.

### Q178. How do you inspect kernel logs?

```bash
dmesg -T
journalctl -k -b
```

### Q179. How do you check kernel taint?

```bash
cat /proc/sys/kernel/tainted
```

Kernel taint flags indicate conditions such as proprietary modules or certain detected issues. Interpret the bitmask using kernel documentation.

---

# 17. Backup, Restore, and Disaster Recovery

### Q180. What should be included in a Linux server backup?

Depending on the system:

- Application data.
- Database-consistent backups.
- Configuration under `/etc`.
- Application configuration and required state.
- User data.
- Certificates and keys through an approved secure process.
- Package and repository configuration.
- System build information.
- Recovery documentation.

A backup plan must define RPO, RTO, retention, encryption, off-site protection, and restore testing.

### Q181. Is RAID a backup?

No. RAID can improve availability after certain disk failures, but it does not protect against deletion, corruption, ransomware, operator mistakes, or site loss.

### Q182. What is the difference between RPO and RTO?

- **RPO:** Maximum acceptable data loss measured in time.
- **RTO:** Maximum acceptable time to restore a service.

### Q183. How do you back up a directory with tar?

```bash
sudo tar --acls --xattrs --numeric-owner \
  -czpf /backup/etc-$(date +%F).tar.gz /etc
```

Check the archive and ensure it is stored on protected backup storage.

### Q184. How do you verify a backup archive?

```bash
tar -tzf /backup/etc-2026-12-01.tar.gz >/dev/null
sha256sum /backup/etc-2026-12-01.tar.gz
```

A readable archive and checksum do not replace a restore test.

### Q185. What is a bare-metal recovery?

Restoring a system from hardware or virtual-machine failure, potentially including bootloader, partitions, filesystems, OS, configuration, applications, and data.

### Q186. How do you test disaster recovery?

Perform scheduled restore exercises in an isolated environment. Verify application functionality, data consistency, identity and network dependencies, certificates, monitoring, and recovery time.

---

# 18. Bash and Operational Scripting

### Q187. What is a Bash script?

A Bash script is a text file containing shell commands and control structures executed by Bash.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

echo "Host: $(hostname)"
echo "Date: $(date -Is)"
```

### Q188. What does `set -euo pipefail` do?

- `-e`: Exit in many cases when a command fails.
- `-u`: Treat unset variables as errors.
- `pipefail`: Make a pipeline return a failure if a command in it fails.

These options improve safety but have edge cases. Understand conditional commands, pipelines, and traps before relying on them.

### Q189. How do you check a command's exit code?

```bash
command
rc=$?
echo "$rc"
```

Zero conventionally indicates success; non-zero indicates an error or another status.

### Q190. What is the difference between `$?`, `$$`, and `$!`?

- `$?`: Exit status of the most recently completed foreground command.
- `$$`: PID of the current shell.
- `$!`: PID of the most recently started background job.

### Q191. How do you use positional parameters?

```bash
#!/usr/bin/env bash
echo "Script: $0"
echo "First argument: ${1:-}"
echo "All arguments: $@"
```

Prefer `"$@"` to preserve argument boundaries.

### Q192. How do you use a loop?

```bash
for host in web01 web02 web03; do
  echo "Checking $host"
  ssh "$host" uptime
done
```

### Q193. How do you validate script syntax?

```bash
bash -n script.sh
shellcheck script.sh
```

### Q194. Why is quoting important in shell scripts?

Quoting prevents unintended word splitting and pathname expansion. Use `"$variable"` and `"$@"` in most cases unless expansion is intentionally required.

### Q195. How do you schedule a script?

Use cron or a systemd timer. For production, consider logging, locking against concurrent runs, environment variables, timeouts, and failure notifications.

### Q196. How do you prevent two copies of a maintenance script from running simultaneously?

Use a locking mechanism such as `flock`:

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

exec 9>/run/lock/my-maintenance.lock
flock -n 9 || exit 0

/usr/local/sbin/do-maintenance
```

Ensure the lock path and permissions are appropriate for the execution user.

---

# 19. Containers and Linux Host Operations

### Q197. What Linux kernel features are important for containers?

Important primitives include:

- Namespaces for isolation of process IDs, networking, mounts, users, and other resources.
- cgroups for resource accounting and limits.
- Capabilities for splitting privileged operations.
- Seccomp for system-call filtering.
- LSMs such as SELinux and AppArmor.
- Overlay and other filesystem mechanisms.

### Q198. What is a namespace?

A namespace isolates a view of a system resource. Containers commonly use PID, network, mount, IPC, UTS, and user namespaces.

### Q199. What are cgroups?

Control groups organize processes and account for or limit resources such as CPU, memory, and I/O. cgroup v2 is the unified hierarchy used by many modern distributions.

### Q200. How do you inspect cgroup version?

```bash
stat -fc %T /sys/fs/cgroup
mount | grep cgroup
```

A `cgroup2fs` result indicates the unified cgroup v2 filesystem.

### Q201. Why can a container report OOM while the host still has free memory?

The container may have reached its cgroup memory limit even though the host has available memory. Inspect container limits, cgroup memory events, and runtime logs.

### Q202. How do you inspect Docker daemon logs?

```bash
sudo systemctl status docker
sudo journalctl -u docker -n 200 --no-pager
```

### Q203. What is the difference between a container and a virtual machine?

Containers share the host kernel and isolate processes using kernel features. Virtual machines run a guest operating system on virtualized hardware through a hypervisor. Their isolation and resource models differ.

### Q204. What Linux host issues commonly affect Kubernetes nodes?

- Disk pressure and inode exhaustion.
- Memory pressure and OOM kills.
- CPU starvation.
- Cgroup driver/configuration mismatch.
- Kernel or runtime incompatibility.
- Container runtime failures.
- DNS and routing problems.
- Time synchronization issues.
- Filesystem or mount failures.
- Certificate and firewall problems.

---

# 20. Monitoring and Observability

### Q205. What is the difference between monitoring and observability?

Monitoring tracks known conditions using metrics, logs, and alerts. Observability is the ability to infer internal system behavior from available telemetry, including metrics, logs, and traces.

### Q206. Which Linux metrics should be monitored?

- CPU utilization and load.
- Memory available and swap activity.
- Disk capacity and inode usage.
- Disk I/O latency and throughput.
- Network throughput, errors, and drops.
- Process and service state.
- File descriptor usage.
- System uptime and time synchronization.
- OOM events and kernel errors.

### Q207. What is Prometheus Node Exporter?

Node Exporter exposes host-level metrics for Prometheus to scrape. It is commonly used to monitor Linux CPU, memory, filesystem, network, and related operating-system metrics.

### Q208. What is the difference between logs and metrics?

Metrics are numeric time-series measurements suited to aggregation and alerting. Logs are timestamped event records with detailed context. Both are necessary for effective troubleshooting.

### Q209. What is an alert threshold?

A condition that triggers an alert when a metric or event meets a defined rule. Thresholds should account for duration, baseline, severity, and operational impact rather than relying only on a single instantaneous value.

### Q210. How do you troubleshoot a server that is slow?

Start by defining the symptom and time window. Check:

```bash
uptime
top
free -h
vmstat 1
iostat -xz 1
ss -s
df -hT
df -ih
journalctl -p warning --since "30 minutes ago"
```

Correlate system metrics with application logs and infrastructure telemetry.

---

# 21. High Availability, Capacity, and Production Operations

### Q211. What is high availability?

High availability is an architecture and operational practice designed to reduce service downtime through redundancy, failure detection, failover, and recovery procedures.

### Q212. What is the difference between high availability and disaster recovery?

HA addresses component or site-local failures to keep a service running or restore it quickly. DR addresses larger disruptions, such as site loss or major data corruption, using recovery sites and backups.

### Q213. What is a single point of failure?

A component whose failure can cause the entire service or critical function to become unavailable.

### Q214. How do you identify single points of failure?

Review dependencies end to end: compute, network, DNS, storage, power, load balancers, databases, identity, certificates, monitoring, and management systems.

### Q215. What is capacity planning?

Estimating future resource requirements using current utilization, growth, workload patterns, performance targets, and failure scenarios.

### Q216. Why should monitoring include disk inodes?

A filesystem can have free bytes but no free inodes. In that case, creating new files can fail even though `df -h` looks healthy.

```bash
df -ih
```

### Q217. What is a maintenance window?

An approved time period for changes that may affect service availability or performance. It should define scope, owners, rollback criteria, communication, and validation.

### Q218. What is a runbook?

A documented operational procedure for common tasks or incidents, including prechecks, commands, expected results, escalation, recovery, and validation.

---

# 22. Senior / Expert-Level Questions

### Q219. A server has high load average but low CPU utilization. What could be happening?

Tasks may be blocked in uninterruptible sleep, commonly due to storage or network filesystem I/O. Investigate D-state processes, disk latency, NFS/storage connectivity, kernel logs, and device health.

```bash
uptime
ps -eo state,pid,ppid,wchan:32,comm | awk '$1 ~ /D/'
iostat -xz 1
dmesg -T | tail -100
```

### Q220. How do you distinguish CPU saturation from I/O wait?

Use `top`, `mpstat`, `vmstat`, and `iostat`. CPU saturation typically shows high user/system CPU and runnable tasks. I/O pressure may show elevated wait, blocked tasks, and device latency. Interpret metrics together.

### Q221. A server has free memory but applications are killed by OOM. Why?

Possible causes include cgroup or systemd memory limits, container memory limits, memory accounting at a different scope, or a process-specific limit. Inspect kernel logs and cgroup memory counters.

### Q222. How would you troubleshoot intermittent network connectivity?

Correlate timestamps and affected endpoints. Check interface counters, routes, ARP/neighbor state, DNS, firewall counters, MTU, packet captures, switch telemetry, and application timeouts. Determine whether failures affect one host, one subnet, one direction, or one protocol.

### Q223. How would you design a secure Linux baseline?

Use supported OS images, timely patching, minimal packages, centralized identity, least privilege, SSH hardening, firewall policy, SELinux/AppArmor, audit logging, time synchronization, secure boot where required, disk encryption where appropriate, vulnerability scanning, and configuration compliance.

### Q224. How do you investigate a suspected compromise?

Preserve evidence and follow the incident-response process. Isolate the host according to incident command, avoid unnecessary changes, collect volatile and persistent evidence using approved tools, review authentication and process activity, and rebuild from trusted images if integrity cannot be established. Do not treat ad-hoc cleanup as proof of recovery.

### Q225. How do you troubleshoot a service that fails after reboot?

Check:

```bash
systemctl status myapp
journalctl -u myapp -b
systemctl cat myapp
systemctl list-dependencies myapp
```

Investigate ordering, missing mounts, environment variables, credentials, DNS/network readiness, permissions, and application dependencies.

### Q226. How do you safely change a production filesystem layout?

Document current mounts and dependencies, confirm backups and restore tests, check filesystem capabilities, plan downtime if needed, validate capacity, stage the change, update fstab using UUIDs, test mounts, and verify application behavior. Never format or repartition a device based only on its device name.

### Q227. How do you handle kernel upgrades in production?

Use approved repositories and a tested maintenance process. Validate compatibility, ensure console or out-of-band access, retain a known-good boot entry, apply to a canary group, reboot, verify services and kernel modules, and proceed gradually. Define rollback criteria.

### Q228. How would you troubleshoot disk latency on a database server?

Check device-level latency and utilization, queue depth, filesystem, multipath/SAN health, kernel errors, workload patterns, database I/O metrics, and competing processes. Coordinate with storage and database teams before changing scheduler, mount, or cache settings.

### Q229. How do you approach a full `/var` filesystem?

Identify the largest directories and files, check logs and package caches, inspect deleted-open files, and verify application retention. Do not delete unknown files. Expand storage or clean only approved data after confirming retention and service requirements.

### Q230. How do you build a standard Linux server image?

Define supported OS versions, partitioning, users, SSH policy, repositories, time sources, firewall, security baseline, monitoring, logging, backup agent, package versions, and bootstrap automation. Test image provisioning and patching before promotion.

---

# 23. Troubleshooting Methodology and Commands

## A repeatable incident workflow

1. **Define impact:** What is unavailable or degraded? Who is affected?
2. **Establish scope:** One process, one host, one rack, one site, or multiple environments?
3. **Record time:** Capture start time and recent changes.
4. **Check health:** CPU, memory, disk, network, services, and logs.
5. **Form a hypothesis:** Identify likely causes based on evidence.
6. **Test safely:** Use read-only checks first.
7. **Apply the smallest safe change:** Follow change control.
8. **Validate:** Confirm the service and its dependencies.
9. **Monitor:** Ensure the issue does not recur.
10. **Document:** Record cause, fix, impact, and preventive action.

## Essential commands

### System identity

```bash
hostnamectl
cat /etc/os-release
uname -r
uptime
who
w
last -x | head
```

### CPU and memory

```bash
top
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
free -h
vmstat 1
lscpu
```

### Disk and filesystem

```bash
lsblk -f
blkid
df -hT
df -ih
du -xhd1 /var 2>/dev/null | sort -h
findmnt
```

### Storage performance

```bash
iostat -xz 1
iotop
lsblk -o NAME,TYPE,SIZE,ROTA,MOUNTPOINTS
```

### Network

```bash
ip -br address
ip route
ip neigh
ss -tulpn
ss -s
ping -c 4 10.10.10.10
traceroute 10.10.10.10
mtr -rw 10.10.10.10
```

### DNS and time

```bash
getent hosts example.com
dig example.com
resolvectl status
timedatectl
chronyc tracking
```

### Services and logs

```bash
systemctl --failed
systemctl status service-name
journalctl -u service-name -n 200 --no-pager
journalctl -p err -b
dmesg -T | tail -100
```

### Security and access

```bash
id
getent passwd username
getent group groupname
sudo -l
getenforce
aa-status
last
lastb
```

### Processes and open files

```bash
ps -ef
pgrep -a process-name
lsof -p PID
lsof -i :8080
lsof +L1
```

---

# 24. Real-World Production Scenarios

Each scenario describes symptoms, investigation, likely causes, remediation, and verification. Adapt commands to the exact distribution, storage architecture, service, and change-management process.

## Scenario 1: Linux Server Is Not Reachable Over SSH

**Situation:** An application server is unreachable from the administration network.

**Investigation from a trusted management host:**

```bash
getent hosts app01
ping -c 4 app01
nc -vz app01 22
ssh -vvv admin@app01
```

If console or out-of-band access is available on the server:

```bash
ip -br address
ip route
systemctl status sshd
ss -lntp | grep ':22'
journalctl -u sshd --since "30 minutes ago"
```

**Possible causes:**

- Incorrect DNS or IP address.
- SSH daemon stopped.
- Firewall or network ACL change.
- Routing failure.
- Full root filesystem preventing normal operation.
- Authentication or account lockout.
- Host key mismatch.

**Resolution:** Establish whether the issue is network-level, service-level, or authentication-level. Correct the specific cause. Avoid opening SSH to all networks as a quick fix.

**Verification:** Test SSH from the intended management source and confirm authentication and audit logging.

## Scenario 2: Root Filesystem Is 100% Full

**Situation:** Services fail to write files and administrators receive disk-space alerts.

**Investigation:**

```bash
df -hT /
df -ih /
sudo du -xhd1 / 2>/dev/null | sort -h
sudo du -xhd1 /var 2>/dev/null | sort -h
sudo lsof +L1
```

**Possible causes:**

- Excessive application logs.
- Package cache growth.
- Core dumps.
- Temporary files.
- Deleted but open files.
- Database or application data unexpectedly stored on root.

**Resolution:**

1. Identify the exact consumer.
2. Confirm retention and ownership.
3. Use supported log rotation or application cleanup.
4. Reopen or rotate logs through the application's supported method.
5. Expand the filesystem if required and approved.
6. Add monitoring and retention controls.

**Do not:** blindly run `rm -rf /var/log/*` or delete unknown application data.

## Scenario 3: Disk Has Free Space but Applications Cannot Create Files

**Situation:** `df -h` shows free capacity, but file creation fails.

**Investigation:**

```bash
df -h
df -ih
find /var -xdev -type f | wc -l
```

**Likely cause:** Inode exhaustion, often caused by very large numbers of small files.

**Resolution:** Identify the directory and application generating files. Apply supported cleanup and retention, or migrate/recreate the filesystem with an appropriate inode density if necessary.

**Verification:** Confirm inode availability and test file creation as the application user.

## Scenario 4: High Load Average but CPU Usage Is Low

**Situation:** Load average is very high, but CPU graphs show low utilization.

**Investigation:**

```bash
uptime
top
ps -eo state,pid,ppid,wchan:32,comm | awk '$1 ~ /D/'
iostat -xz 1
dmesg -T | tail -100
```

**Possible causes:**

- Storage latency.
- NFS or remote filesystem stalls.
- Failing disk or path.
- Block-device queueing.
- Kernel-level I/O wait.

**Resolution:** Identify the blocked resource and coordinate with storage/network teams. Do not assume adding CPU will fix an I/O bottleneck.

## Scenario 5: Application Is Killed by the OOM Killer

**Situation:** A service unexpectedly terminates and kernel logs mention out-of-memory.

**Investigation:**

```bash
journalctl -k | grep -i -E 'oom|out of memory|killed process'
free -h
ps aux --sort=-%mem | head
systemctl show myapp -p MemoryMax -p MemoryHigh
```

For cgroup v2, inspect the service's cgroup memory files where applicable.

**Possible causes:**

- Memory leak.
- Workload growth.
- Too-small VM memory.
- systemd or container memory limit.
- Multiple workloads competing for memory.

**Resolution:** Determine whether host-wide or cgroup-local memory pressure occurred. Fix the workload or limit based on evidence; do not simply disable OOM behavior.

## Scenario 6: NGINX Service Fails After Configuration Change

**Situation:** NGINX will not start after a configuration deployment.

**Investigation:**

```bash
sudo nginx -t
sudo systemctl status nginx
sudo journalctl -u nginx -n 100 --no-pager
```

**Possible causes:**

- Syntax error.
- Missing certificate or key.
- Incorrect file permissions.
- Port already in use.
- SELinux denial.
- Invalid upstream or include path.

**Resolution:** Restore the last known-good configuration or correct the invalid directive. Validate before reload:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

**Verification:** Check service state, listening socket, and application endpoint.

## Scenario 7: Service Starts Manually but Fails During Boot

**Situation:** An application works after an administrator starts it manually, but fails after reboot.

**Investigation:**

```bash
systemctl status myapp
journalctl -u myapp -b
systemctl cat myapp
systemctl list-dependencies myapp
findmnt
```

**Possible causes:**

- Missing mount dependency.
- Wrong startup ordering.
- Environment variables only present in an interactive shell.
- Network or DNS not ready.
- Credentials or secrets unavailable.
- Incorrect working directory or permissions.

**Resolution:** Define service environment and dependencies in the unit. Use `After=network-online.target` with the appropriate wait-online service only when network readiness is genuinely required. Add explicit mount dependencies where necessary.

## Scenario 8: DNS Resolution Fails on One Server

**Situation:** One server cannot resolve internal hostnames while other hosts can.

**Investigation:**

```bash
cat /etc/resolv.conf
cat /etc/nsswitch.conf
getent hosts repo.internal
dig repo.internal
dig @10.10.10.10 repo.internal
ip route
```

**Possible causes:**

- Wrong resolver address.
- Search-domain issue.
- systemd-resolved configuration mismatch.
- Firewall blocks DNS.
- Stale or incorrect `/etc/hosts`.
- Split-DNS policy difference.

**Resolution:** Correct the resolver configuration through the distribution's network-management mechanism. Avoid manually editing a generated `/etc/resolv.conf` without understanding its owner.

## Scenario 9: TLS Connection Fails Because of Certificate Validation

**Situation:** `curl` or an application reports certificate verification errors.

**Investigation:**

```bash
date -Is
openssl s_client -connect repo.example.com:443 -servername repo.example.com -showcerts
curl -Iv https://repo.example.com/
```

Check:

- System clock.
- Certificate expiration.
- SAN hostname.
- Full certificate chain.
- Trusted CA store.
- Proxy TLS interception.
- Application-specific trust store.

**Resolution:** Install the approved CA chain using the distribution's supported trust-store process and update trust. Do not use `curl -k` as a production fix.

## Scenario 10: Filesystem Mount Causes Boot to Enter Emergency Mode

**Situation:** A server enters emergency mode after a storage device is unavailable.

**Investigation using console/recovery access:**

```bash
cat /etc/fstab
blkid
lsblk -f
findmnt --verify
```

**Possible causes:**

- Incorrect UUID.
- Device missing.
- Filesystem corruption.
- Invalid mount options.
- Network filesystem unavailable.

**Resolution:** Verify the device and filesystem. Correct the fstab entry. Use `nofail` only for mounts that are genuinely non-critical to boot. Test with `mount -a` before rebooting.

## Scenario 11: SSH Authentication Suddenly Stops Working

**Situation:** Users receive `Permission denied (publickey)`.

**Investigation:**

```bash
ssh -vvv user@server
sudo journalctl -u sshd --since "30 minutes ago"
sudo sshd -t
sudo ls -ld /home/user /home/user/.ssh
sudo ls -l /home/user/.ssh/authorized_keys
```

**Possible causes:**

- Incorrect ownership or permissions.
- Public key removed or changed.
- Account locked or expired.
- SSH policy changed.
- Invalid sshd configuration.
- Home directory mounted read-only or unavailable.

**Resolution:** Restore the intended key and permissions through a trusted channel, validate sshd configuration, then reload the service. Keep a working privileged session or console access during SSH changes.

## Scenario 12: Network Service Is Running but Port Is Not Reachable

**Situation:** systemd reports a service as active, but clients cannot connect.

**Investigation on server:**

```bash
systemctl status myapp
ss -lntp
ip -br address
ip route
sudo firewall-cmd --list-all
```

From a client:

```bash
nc -vz server01 8080
curl -v http://server01:8080/health
```

**Possible causes:**

- Service bound only to localhost.
- Wrong port.
- Host firewall.
- Upstream network ACL.
- Application not accepting connections.
- Incorrect route or DNS.

**Resolution:** Confirm the intended bind address and port, then adjust the correct firewall or network policy with least privilege.

## Scenario 13: Time Drift Breaks TLS or Authentication

**Situation:** Applications report certificate or authentication failures, and logs have inconsistent timestamps.

**Investigation:**

```bash
timedatectl
chronyc tracking
chronyc sources -v
systemctl status chronyd
```

**Possible causes:**

- NTP service stopped.
- DNS or routing to time sources broken.
- Incorrect time source.
- VM clock behavior.
- Firewall blocking NTP.

**Resolution:** Restore access to approved time sources and ensure the time service is healthy. Do not manually jump system time on a production database or cluster without assessing impact.

## Scenario 14: A Deleted Log File Does Not Release Disk Space

**Situation:** An administrator deletes a large log, but `df` does not show recovered capacity.

**Investigation:**

```bash
sudo lsof +L1
```

Identify the process and deleted file.

**Resolution:** Use the application's supported log-reopen signal or controlled service restart. Confirm the open descriptor is released and filesystem usage decreases.

## Scenario 15: Kernel Upgrade Causes a Network or Storage Driver Failure

**Situation:** After rebooting into a new kernel, an interface or storage device is missing.

**Investigation:**

```bash
uname -r
journalctl -k -b
lsmod
lspci -k
ip -br link
lsblk
```

**Possible causes:**

- Driver module missing.
- DKMS build failure.
- Module incompatibility.
- Initramfs missing required driver.
- Firmware issue.

**Resolution:** Use console access and boot the known-good kernel if necessary. Rebuild or install the approved driver/module and initramfs according to distribution procedures. Do not remove the previous working kernel before validation.

## Scenario 16: SELinux Blocks an Application After Deployment

**Situation:** File permissions look correct, but the application receives permission denied.

**Investigation:**

```bash
getenforce
sudo ausearch -m AVC -ts recent
ls -Z /path/to/application/data
```

**Resolution:** Identify the denied operation and correct file labels or policy. For standard paths:

```bash
sudo restorecon -Rv /path/to/application/data
```

For custom paths, define a persistent file-context rule with approved SELinux tooling. Do not disable SELinux to bypass the denial.

## Scenario 17: A Server Has Packet Loss or Intermittent Connectivity

**Situation:** Applications intermittently time out.

**Investigation:**

```bash
ip -s link
ethtool eth0
ip route
ip neigh
ss -s
mtr -rw destination.example
sudo tcpdump -ni eth0 host 10.10.10.20
```

**Possible causes:**

- Interface errors or drops.
- Duplex/speed mismatch.
- Congested link.
- MTU mismatch.
- Routing asymmetry.
- Firewall or connection tracking limits.
- Upstream network issue.

**Resolution:** Correlate host counters with switch/router telemetry and packet captures. Escalate with timestamps, source/destination, protocol, and evidence.

## Scenario 18: Production Server Must Be Patched and Rebooted Safely

**Situation:** Security updates require a reboot, but the application must remain available.

**Safe workflow:**

1. Confirm maintenance approval and impact.
2. Verify backups and recovery access.
3. Check cluster/application redundancy.
4. Drain or fail over workload.
5. Patch one node or one failure domain at a time.
6. Reboot.
7. Verify kernel, network, storage, services, and application health.
8. Return node to service.
9. Continue to the next node only after validation.
10. Monitor after completion.

**Useful checks:**

```bash
uname -r
systemctl --failed
df -hT
ip -br address
timedatectl
journalctl -p err -b
```

Never reboot all members of an HA cluster simultaneously unless the architecture and approved procedure explicitly allow it.

---

# 25. Security and Operational Best Practices

## Access and identity

- Use centralized identity where appropriate.
- Avoid shared administrator accounts.
- Apply least privilege and controlled sudo rules.
- Protect SSH private keys.
- Disable direct root SSH only after validating alternative privileged access.
- Review inactive and expired accounts.

## OS and patch management

- Use supported distribution releases.
- Apply security updates through approved repositories.
- Test patches in lower environments.
- Use staged production rollouts.
- Retain a known-good kernel where policy allows.
- Track end-of-life dates.

## Network and host security

- Restrict inbound ports.
- Use host firewalls and network segmentation.
- Keep SELinux or AppArmor enabled.
- Minimize installed packages and exposed services.
- Validate TLS certificates and trust chains.
- Synchronize time.

## Storage and backup

- Monitor bytes and inodes.
- Monitor disk latency and filesystem errors.
- Use stable filesystem identifiers in fstab.
- Keep tested backups.
- Encrypt sensitive backup data.
- Test restoration regularly.
- Do not treat RAID as backup.

## Monitoring and operations

- Monitor CPU, memory, disk, network, services, and kernel errors.
- Centralize logs.
- Define alert ownership and escalation.
- Maintain runbooks.
- Record production changes.
- Perform post-incident reviews.
- Automate repeatable operations with reviewed scripts and configuration management.

---

# 26. Quick Reference

| Task | Command |
|---|---|
| OS version | `cat /etc/os-release` |
| Kernel version | `uname -r` |
| Host information | `hostnamectl` |
| Uptime/load | `uptime` |
| CPU details | `lscpu` |
| Memory | `free -h` |
| Processes | `ps aux` |
| Disk capacity | `df -hT` |
| Inodes | `df -ih` |
| Block devices | `lsblk -f` |
| Mounts | `findmnt` |
| LVM | `pvs; vgs; lvs` |
| Listening ports | `ss -tulpn` |
| IP addresses | `ip -br address` |
| Routes | `ip route` |
| DNS | `getent hosts name; dig name` |
| Time | `timedatectl` |
| Service status | `systemctl status name` |
| Failed services | `systemctl --failed` |
| Service logs | `journalctl -u name` |
| Kernel logs | `journalctl -k -b` |
| Open files | `lsof -p PID` |
| Deleted open files | `lsof +L1` |
| SELinux status | `getenforce` |
| AppArmor status | `aa-status` |
| Firewall status | `firewall-cmd --list-all` or `ufw status` |

---

# 27. Interview Checklist and Answering Framework

## Core knowledge checklist

- [ ] Explain kernel, user space, processes, threads, and system calls.
- [ ] Explain Linux boot sequence, GRUB, initramfs, and systemd.
- [ ] Navigate the filesystem hierarchy.
- [ ] Explain inodes, hard links, and symbolic links.
- [ ] Manage users, groups, permissions, ACLs, and sudo.
- [ ] Diagnose CPU, memory, load, and I/O problems.
- [ ] Manage systemd services and inspect journal logs.
- [ ] Manage packages and repositories on Debian and RHEL families.
- [ ] Explain partitions, LVM, RAID, filesystems, and mounts.
- [ ] Troubleshoot DNS, routes, ports, packet loss, and SSH.
- [ ] Explain firewalls, SELinux, and AppArmor.
- [ ] Manage logs, rotation, and deleted-open files.
- [ ] Understand kernel modules and sysctl.
- [ ] Build and validate backups and restore procedures.
- [ ] Write safe Bash scripts.
- [ ] Explain namespaces and cgroups.
- [ ] Design monitoring, HA, patching, and DR processes.
- [ ] Troubleshoot production incidents methodically.

## Practical tasks to rehearse

1. Identify OS, kernel, CPU, memory, and disk layout.
2. Create users and groups with controlled sudo access.
3. Configure shared directories with setgid and ACLs.
4. Create and manage a systemd service.
5. Find the top disk-space consumers and diagnose inode exhaustion.
6. Create an LVM logical volume and safely extend a filesystem in a lab.
7. Troubleshoot a failed mount using UUIDs and fstab validation.
8. Diagnose a DNS resolution failure.
9. Diagnose a listening-port and firewall issue.
10. Investigate high load, high CPU, memory pressure, and I/O wait.
11. Inspect SELinux denials without disabling SELinux.
12. Write a Bash script with safe error handling and locking.
13. Diagnose a deleted-open log file.
14. Perform a staged patch and reboot exercise in a lab.
15. Restore a backup and validate the application.

## How to answer senior-level scenario questions

Use this structure:

1. **Impact:** What service and users are affected?
2. **Scope:** One process, host, subnet, cluster, or site?
3. **Timeline:** When did it begin, and what changed?
4. **Evidence:** What do metrics, logs, kernel messages, and network tests show?
5. **Hypothesis:** Which layer is most likely responsible?
6. **Safe test:** What read-only test can confirm or reject the hypothesis?
7. **Remediation:** What is the smallest safe corrective action?
8. **Validation:** How will you prove the service is healthy?
9. **Recovery:** What is the rollback or restore path?
10. **Prevention:** What monitoring, automation, or process change prevents recurrence?

## Final interview advice

A strong Linux administrator or DevOps engineer should not only memorize commands. They should understand what each command measures, what it changes, its risks, and how its result fits into the overall system.

For every production scenario, be prepared to explain:

- What you check first and why.
- How you distinguish symptoms from root cause.
- Which commands are read-only and which change the system.
- How you protect availability and data.
- How you validate the fix.
- What you do if the first remediation fails.
- How you prevent the same incident from happening again.

---

**End of Linux System Administration & DevOps Interview Guide**
