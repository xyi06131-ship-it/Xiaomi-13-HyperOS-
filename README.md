# Xiaomi 13 (HyperOS) 内核与系统流畅优化档案

本档案记录了在 **Xiaomi 13 (8GB RAM, UFS)** 上针对 **HyperOS (Rooted, `5.15.195-Reimu` 内核)** 进行的日常流畅度、响应速度与触控跟手性调优方案。

> **核心原则**：在保证日常续航与温控稳定的前提下，减少后台抢占、降低 I/O 与内存回收抖动，并微调触控 THP 响应延迟。

---

## 1. 测试与适用环境

| 项目 | 详情 |
| :--- | :--- |
| **机型** | Xiaomi 13 (8GB RAM / UFS) |
| **系统** | HyperOS (已 Root / KernelSU) |
| **内核** | `5.15.195-Reimu` |
| **网络拥塞控制** | `pixie` (内核默认，已针对移动端优化，保持不变) |
| **UFS 调度器** | `ssg` (内核默认，适合安卓前台 I/O 优先，保持不变) |

---

## 2. 优化参数总览

### ① CPU 调度 (`uclamp` & `walt`)
* **`top-app`**：`latency_sensitive = 1`，`uclamp.min = 10`（前台交互优先调度与最低算力保底）
* **`background` / `system-background`**：`uclamp.max = 30` / `40`（限制后台算力上限，防止后台任务抢占大核导致前台掉帧）
* **`walt` 升降频阻尼**：`up_rate_limit_us = 500`，`down_rate_limit_us = 2000`（升频更快、降频略缓，提升滑动跟手性）
* **`walt` 高速频点触发门槛 (`hispeed_load`)**：`policy0 = 80`，`policy3 = 85`，`policy7 = 90`（小中核更积极拉高频率，超大核保持 `90` 控制功耗与发热）

### ② 虚拟内存 (VM) 与 UFS 闪存
* **`vfs_cache_pressure`**：`100` → **`60`**（适当保留文件目录缓存，二次冷启动应用更干脆）
* **`page-cluster`**：`1` → **`0`**（关闭 ZRAM 换入预读，减少无用内存拷贝与切后台微卡）
* **`swappiness`**：保持 **`100`**（8GB 运存配合 ZRAM 避免可用内存见底时频繁杀后台）
* **`read_ahead_kb`**：`512` → **`256`**（从偏大默认值微调为均衡值，改善随机小文件读取响应）
* **`iostats` / `add_random`**：设为 **`0`**（关闭块设备统计与随机数熵池采集开销）

### ③ 触控与系统交互
* **`long_press_timeout`** (`secure`)：`400` → **`250`** ms（缩短长按判定延迟）
* **`pointer_speed`** (`system`)：`0` → **`3`**（适当提高指针/滑动响应速度）
* **`touch_thp_smooth`**：`0`（默认托管） → **`1`**（手动降低平滑滤波延迟）
* **`touch_thp_movethd`**：`0`（默认托管） → **`1`**（手动降低滑动起手触发阈值）

---

## 3. 开机自启脚本 (`uclamp_smooth.sh`)

将以下脚本保存至 `/data/adb/service.d/uclamp_smooth.sh` 并赋予 `755` 权限。脚本会等待系统完全启动 (`sys.boot_completed=1`) 后再延迟 5 秒执行，确保不被系统初始化覆盖。

```sh
#!/system/bin/sh
# 等待系统完全启动后再延迟 5 秒执行
while [ "$(getprop sys.boot_completed)" != "1" ]; do
  sleep 2
done
sleep 5

# 1. 前台 uclamp 流畅保底 + 后台算力上限
if [ -d /dev/cpuctl/top-app ]; then
  echo 1 > /dev/cpuctl/top-app/cpu.uclamp.latency_sensitive 2>/dev/null
  echo 10 > /dev/cpuctl/top-app/cpu.uclamp.min 2>/dev/null
fi
if [ -d /dev/cpuctl/background ]; then
  echo 30 > /dev/cpuctl/background/cpu.uclamp.max 2>/dev/null
fi
if [ -d /dev/cpuctl/system-background ]; then
  echo 40 > /dev/cpuctl/system-background/cpu.uclamp.max 2>/dev/null
fi

# 2. walt 升/降频阻尼
for p in /sys/devices/system/cpu/cpufreq/policy*/walt; do
  echo 500 > $p/up_rate_limit_us 2>/dev/null
  echo 2000 > $p/down_rate_limit_us 2>/dev/null
done

# 3. walt 高速频点触发门槛（超大核保持 90 省电）
echo 80 > /sys/devices/system/cpu/cpufreq/policy0/walt/hispeed_load 2>/dev/null
echo 85 > /sys/devices/system/cpu/cpufreq/policy3/walt/hispeed_load 2>/dev/null

# 4. 虚拟内存与缓存优化
echo 60 > /proc/sys/vm/vfs_cache_pressure 2>/dev/null
echo 0 > /proc/sys/vm/page-cluster 2>/dev/null

# 5. UFS 闪存预读与统计减负（保持 [ssg] 调度器不动）
echo 256 > /sys/block/sda/queue/read_ahead_kb 2>/dev/null
echo 0 > /sys/block/sda/queue/iostats 2>/dev/null
echo 0 > /sys/block/sda/queue/add_random 2>/dev/null

# 6. 触控 THP 跟手度微调
echo 1 > /sys/class/touch/touch_dev/touch_thp_smooth 2>/dev/null
echo 1 > /sys/class/touch/touch_dev/touch_thp_movethd 2>/dev/null
```

### 系统层触控参数（只需执行一次，持久生效）
```sh
su -c "settings put secure long_press_timeout 250; settings put system pointer_speed 3"
```

---

## 4. 一键状态检查命令

重启进桌面等待约 10 秒后，在 Termux 中执行以下命令核对所有参数是否正常生效：

```sh
su -c '
echo "=== 1. uclamp ==="
echo "top-app latency_sensitive: $(cat /dev/cpuctl/top-app/cpu.uclamp.latency_sensitive)"
echo "top-app min: $(cat /dev/cpuctl/top-app/cpu.uclamp.min)"
echo "background max: $(cat /dev/cpuctl/background/cpu.uclamp.max)"
echo "system-background max: $(cat /dev/cpuctl/system-background/cpu.uclamp.max)"

echo "=== 2. walt rate_limit_us ==="
head -n 1 /sys/devices/system/cpu/cpufreq/policy*/walt/*rate_limit_us

echo "=== 3. walt hispeed_load ==="
head -n 1 /sys/devices/system/cpu/cpufreq/policy*/walt/hispeed_load

echo "=== 4. VM 内存 ==="
echo "vfs_cache_pressure: $(cat /proc/sys/vm/vfs_cache_pressure)"
echo "page-cluster: $(cat /proc/sys/vm/page-cluster)"

echo "=== 5. UFS 闪存 ==="
echo "read_ahead_kb: $(cat /sys/block/sda/queue/read_ahead_kb)"
echo "iostats: $(cat /sys/block/sda/queue/iostats)"
echo "add_random: $(cat /sys/block/sda/queue/add_random)"

echo "=== 6. 触控 THP & 系统参数 ==="
echo "touch_thp_smooth: $(cat /sys/class/touch/touch_dev/touch_thp_smooth)"
echo "touch_thp_movethd: $(cat /sys/class/touch/touch_dev/touch_thp_movethd)"
echo "long_press_timeout: $(settings get secure long_press_timeout)"
echo "pointer_speed: $(settings get system pointer_speed)"
'
```

---

## 5. 推荐配套系统设置

* **关闭内存扩展**：系统设置 → 更多设置 → 内存扩展 → 关闭（避免 8GB 运存产生额外闪存 I/O 延迟）。
* **手动全量 Dex2OAT 编译**（更新系统或安装大量应用后执行，插电息屏运行约 3~10 分钟）：
  ```sh
  su -c "cmd package bg-dexopt-job"
  ```
* **避免调度模块冲突**：确保未同时开启其他覆盖 `uclamp` / `walt` 节点的第三方调度模块。

---

## 6. 恢复默认设置

如需完整回退到系统原厂状态：

```sh
# 1. 移除开机脚本
su -c "rm -f /data/adb/service.d/uclamp_smooth.sh"

# 2. 还原系统层触控参数
su -c "settings put secure long_press_timeout 400; settings put system pointer_speed 0"

# 3. 还原触控 THP 节点并重启手机（重启后内核/VM/I/O 参数自动恢复默认）
su -c "echo 0 > /sys/class/touch/touch_dev/touch_thp_smooth; echo 0 > /sys/class/touch/touch_dev/touch_thp_movethd"
```

---

*本配置仅在 `Xiaomi 13 + HyperOS + 5.15.195-Reimu` 环境下验证有效，不同内核或机型节点路径可能存在差异，请先备份或临时测试后再固化。*