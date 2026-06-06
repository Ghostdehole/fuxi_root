#  小米 13 满血内核 Root 与终极隐身白皮书

> **【核心安全与底线警告】**
> 1. **数据熔断预警**：关闭 `vbmeta` 验证将 **100% 触发安卓系统格式化**。执行前务必备份所有核心数据！
> 2. **救砖底线**：全程在电脑上保留一份官方完整的线刷包。确认手机 Bootloader 已完全解锁。
> 3. **认知底线**：本教程涉及底层内核编译与 VFS 级隐藏，请保持耐心，严格遵循每一步的命令与校验。

---

##  第一阶段：原厂固件提取与 VINTF 绝对校验

*目标：获取跳板镜像，并确立内核编译的绝对基准，防止 GKI 跨版本变砖。*

1. 下载与手机当前系统版本（如 `3.0.307.0.WMCCNXM`）完全一致的官方线刷包并解压。
2. 从 `images` 文件夹提取以下核心文件至电脑桌面：
   * `init_boot.img` （用于制作临时 Root 跳板）
   * `vbmeta.img` （用于切断启动链验证）
   * `boot.img` （仅作为原厂备份与校验基准）
3. **极客校验（防 VINTF 校验失败）**：
   在 Linux 电脑终端执行以下命令，查看原厂内核的精确 GKI 版本标识：
   ```bash
   strings boot.img | grep "Linux version"
   ```
   *确认输出中包含类似 `5.15` 及 `android13`（或 `android14`）字样。**此信息将直接决定第二阶段 `repo init` 的分支选择，必须绝对一致！***

---

##  第二阶段：构建纯净且密封的 GKI 源码环境

*目标：在绝对纯净的 Google 密封编译系统中拉取源码，确保徕卡/WiFi/触控驱动 100% 匹配。*

**1. 基础环境铺设**
```bash
sudo apt update -y && sudo apt install -y git curl ccache flex bison build-essential zip zlib1g-dev g++-multilib make python3 bc device-tree-compiler
mkdir -p ~/bin
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
chmod a+x ~/bin/repo
export PATH=~/bin:$PATH
```

**2. 精准源码溯源**
```bash
mkdir -p ~/gki-kernel && cd ~/gki-kernel
#  核心：将下方的 common-android13-5.15 替换为你第一阶段校验出的准确分支！
repo init -u https://android.googlesource.com/kernel/manifest -b common-android13-5.15
repo sync -c -j$(nproc)
cd common
# 时光回滚到小米 13 对应的精确提交哈希（请根据社区最新适配哈希调整）
git checkout 6f2f96be86b9
```

---

##  第三阶段：SukiSU Ultra 极简生态注入

*目标：彻底抛弃手动打 SUSFS 补丁的旧时代做法，利用 SukiSU 的 KPM（内核补丁管理器）实现内存级无痕隐藏。*

**1. SukiSU Ultra 原生注入**
```bash
cd ~/gki-kernel/common
# 一键拉取代码并链接目录，SukiSU 内部已完美集成 SUSFS 逻辑
curl -LSs "https://raw.githubusercontent.com/SukiSU-Ultra/SukiSU-Ultra/main/kernel/setup.sh" | bash
```

**2. 优雅配置内核特性**
```bash
# 启用 KSU 及关联隐藏功能（绝不使用 AUTO_ADD，避免挂载空间冲突）
scripts/config --file arch/arm64/configs/gki_defconfig \
    -e KSU \
    -e KPM \
    -e KSU_SUSFS \
    -e KSU_SUSFS_SUS_PATH \
    -e KSU_SUSFS_SUS_MOUNT \
    -e KSU_SUSFS_SPOOF_UNAME \
    -e KSU_SUSFS_ENABLE_LOG

# 终端校验配置状态（输出 y 则成功）
scripts/config --file arch/arm64/configs/gki_defconfig --state KSU
```

---

##  第四阶段：密封编译与 AK3 智能打包

*目标：完成内核编译，并封装为支持 A/B 槽位自适应的刷机包。*

**1. 编译核心 Image（含网络熔断保护）**
```bash
cd ~/gki-kernel
#  极客提示：首次运行会从 Google 拉取数 GB 依赖。若遇网络超时，请先在终端配置代理：
# export http_proxy=http://127.0.0.1:7890 && export https_proxy=http://127.0.0.1:7890
# 若编译中途报错，务必先执行 tools/bazel clean --expunge 清理脏缓存再重试！
tools/bazel run //common:kernel_aarch64_dist -- --destdir=out/dist
```

**2. AK3 封装（保留 A/B 分区自适应能力）**
```bash
cd ~
git clone https://github.com/osm0sis/AnyKernel3.git
cd AnyKernel3
cp ~/gki-kernel/out/dist/Image ./

# 仅修改为 GKI VSR 架构支持，坚决保留 block=auto 让脚本自动寻找 boot_a/boot_b
sed -i 's/is_slot_device=0/is_slot_device=1/g' anykernel.sh

zip -r9 AK3-fuxi-SukiSU.zip * -x .git README.md *placeholder
```
*将生成的 `AK3-fuxi-SukiSU.zip` 传至手机内部存储。*

---

##  第五阶段：无缝权限交接与完美隐身协议

*目标：完美解决“Root 丢失”与“Magisk 残留”的逻辑死锁，实现从 Magisk 到 SukiSU 的物理级平滑过渡。*

**1. 建立临时 Magisk 跳板**
1. 在电脑端，使用 Magisk App 的“修补”功能，处理原厂 `init_boot.img`，生成 `patched_init_boot.img` 并传回电脑。
2. 手机进 Fastboot 模式连接电脑：
   ```bash
   fastboot flash vbmeta --disable-verity --disable-verification vbmeta.img
   #  此时触发清数据，手机将重启并进入系统
   fastboot flash init_boot patched_init_boot.img
   fastboot reboot
   ```

**2. 注入极客内核**
1. 手机开机，安装社区修复版 **[Kernel Flasher (fatalcoder524 分支)](https://github.com/fatalcoder524/KernelFlasher/)**（彻底规避原版在 SUSFS 环境下的 I/O 挂起问题）。
2. 赋予其 Magisk Root 权限，选择 `Flash AK3 zip`，刷入刚才制作的 `AK3-fuxi-SukiSU.zip`。
3. **重启手机**。

**3. 权限接管与 Magisk 物理抹除（封神之作：避开卸载死锁）**
*此时你的手机拥有：SukiSU 极客内核 + Magisk 提供的 Ramdisk 环境。*
1. 安装并打开 **SukiSU Manager**。
2. 在首页点击 **安装 (Install)** -> **直接安装 (Direct Install)**。
   *(原理：SukiSU 会将它的 `ksud` 守护进程完美写入 `init_boot` 分区，真正完成底层接管！)*
3. **重启手机**，确认 SukiSU Manager 显示“工作中”。
4. **核心清理（绝对不要点 Magisk 的“卸载”按钮！）**：
   * 打开 MT 管理器（或任意文件管理器），授予 SukiSU Root 权限。
   * 进入 `/data/adb/` 目录，**手动删除 `magisk` 整个文件夹**。
   * 进入系统设置 -> 应用管理，正常“卸载” Magisk App。
5. **最后重启一次**。
*(结果：Magisk 的物理文件与 App 被彻底抹除，银行扫描不到任何痕迹；而 SukiSU 内核与守护进程稳如泰山，Root 权限完美保留！)*

---

##  第六阶段：前沿防检测与满血调度矩阵

*目标：构建硬件级防风控阵列，释放 GKI 纯血内核的性能。*

打开 SukiSU Manager，进入模块页面，直接刷入以下阵列：

**硬件级防风控矩阵 (银行/Google 必杀)**
1. **ZygiskNext**：底层 Hook 载体，替代 Magisk 自带的 Zygisk。
2. **TrickyStore (欺诈商店)**：
   * **绝对规则**：抛弃软件认证的幻想。必须在 TG 频道或 Github 获取有效的 **`keybox.xml`**，放入 `/data/adb/tricky_store/` 目录。
   * 这将使你的 TEE 认证达到 `HARDWARE` 级别，交行、农行指纹支付及 Google Wallet 100% 满血复活。
3. **SUSFS Config 社区模块**：在模块端配置隐藏规则，抹除 `/data/adb` 的 VFS 挂载痕迹。
4. **Hide MyApps**：将所有银行、交管 App 列入黑名单，屏蔽 SukiSU Manager 等敏感包名。

**GKI 满血调优阵列**
1. **Scene 7**：在纯血 GKI（缺乏小米原厂温控墙）的情况下必装。使用“动态响应”策略接管 CPU 调度，日常极致省电，游戏满血释放。
2. **LSPosed (Zygisk版)** + **Cemiuller**：深度定制 HyperOS UI，去除系统广告，强制解锁全局高刷与动画过渡。
