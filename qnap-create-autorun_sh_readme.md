# QNAP auto run
开机自启设置

---
- [QNAP auto run](#qnap-auto-run)
  - [autorun.sh 机制说明](#autorunsh-机制说明)
    - [关键结论](#关键结论)
    - [实操建议](#实操建议)
  - [安装日志 install log](#安装日志-install-log)
  - [参考链接](#参考链接)

---

## autorun.sh 机制说明

针对 QNAP（Linux 5.10.60-qnap）这类设备，开机自启脚本应**优先按 QNAP 官方支持的 `autorun.sh` 机制**来做，不要先假设是通用 Linux 的 `/etc/rc.local` 或 systemd。

### 关键结论

- **官方路径**：QNAP 官方 FAQ（2026-03-31）明确提到，适用对象是「支持自定义 `autorun.sh` 的 QTS / QuTS hero」，脚本放在 `/tmp/config/autorun.sh`，并要求在控制面板里启用 autorun 功能。
- **排查方法**：直接在 `autorun.sh` 开头加蜂鸣和日志，确认开机时是否真的被触发。
- **systemd**：不是 QNAP 这类系统里最该优先看的启动入口。
- **rc.local**：在 QNAP 上并不算官方主路径，很多版本里也不适合作为持久方案。
- **autorun.sh 本质**：是在 QNAP 默认卷和 DOM 之间建立 autorun 环境，让脚本随开机执行（社区脚本说明，2025-04-26）。
- **启动时序**：`autorun.sh` 执行时机**早于 QPKG 启动**；如果脚本依赖某些应用或网络服务，单纯 `sleep` 可能解决不了，因为它仍处在较早的启动阶段。

### 实操建议

| 项目 | 建议 |
|------|------|
| 优先检查/使用 | `/tmp/config/autorun.sh` |
| 同时确认 | QTS / QuTS hero 里是否已启用 autorun |
| 不建议 | 把 `/etc/rc.local` 当成首选持久入口 |
| 依赖项 | 若脚本依赖 QPKG、网络、挂载点，启动时序需单独处理 |


## 安装日志 install log

```text
[dysonnnn@NASxxxx /share/XXXXXX_media/software-linux/software-nas-qnap][2026-07-08T23:50:43]
$ sudo bash create-autorun.sh
create-autorun.sh v250930
info: NAS model: TS-464C
info: QTS version: 5.2.9 build 20260514
info: default volume: /share/CACHEDEV1_DATA
info: autorun partition should be: /dev/mmcblk0p6
done: mounted ext2 device: /dev/mmcblk0p6 -> /tmp/create-autorun.DCFCc8
info: confirmed partition tag-file exists: 'uLinux.conf' (we're in the right place)
done: created script processor: /share/CACHEDEV1_DATA/.system/autorun/autorun.sh
done: created script store: /share/CACHEDEV1_DATA/.system/autorun/scripts
done: created symlink from autorun partition to: autorun.sh
done: enabled 'autorun.sh' in QTS
done: unmounted ext2 autorun partition: /tmp/create-autorun.DCFCc8
info: please place your startup scripts into: /share/CACHEDEV1_DATA/.system/autorun/scripts
info: your 'autorun.sh' file is located at: /share/CACHEDEV1_DATA/.system/autorun/autorun.sh
```

## 参考链接

- QNAP 官方 FAQ: How to Confirm Whether autorun.sh Actually Runs at Boot
  https://www.qnap.com/en-ph/how-to/faq/article/how-to-confirm-whether-autorun-sh-actually-runs-at-boot
- QNAP Community: [SCRIPT] create-autorun.sh
  https://community.qnap.com/t/script-create-autorun-sh/1096
- QNAP Community 补充说明：autorun.sh 早于 QPKG 启动
  https://community.qnap.com/t/script-create-autorun-sh/1096/3
