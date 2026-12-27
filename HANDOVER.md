# HANDOVER — Chuyển tiếp sang dự án mới: OS mới toanh cho Galaxy A70 (a70q)

Tài liệu này là bản giao hoàn chỉnh: dự án hiện tại dừng ở đâu, những gì tái sử dụng được cho
dự án OS mới, và cách bắt đầu. Đọc kèm: `ERRORS.md` (toàn bộ lỗi + bài học), `pmos/README.md`
(hướng dẫn build/cài), `pmos/mainline/README.md` (kernel mainline), `pmos/research/mainline.md`
(khảo sát), `GPU-PORT.md` (lộ trình GPU accel), `WINDOWS.md` (môi trường Windows).

---

## 1. Trạng thái khi dừng (2026-12-27)

### 1.1 Hai kernel đã chạy trên máy này

| | Downstream 4.14.190-perf (BOOT) | Mainline 7.3.4-a70q (RECOVERY, mặc định) |
|---|---|---|
| Màn hình, cảm ứng, WiFi/hotspot, BT, audio loa/tai nghe/mic, cảm biến, thẻ nhớ, OTG, đèn pin, % pin, suspend | ✅ | ✅ |
| GPU accel (Vulkan + GL, turnip-kgsl → Zink, glmark2 73) | ✅ | ❌ (patch A612 msm-drm đã có sẵn `patches-off/1004` — chưa bật) |
| Giải mã video phần cứng (venus 1080p ~18% CPU) | ❌ | ✅ |
| Camera libcamera 4 cam | ❌ | 🟡 (chưa lấy nét) |
| Tai nghe USB-C OTG | chưa thử | ✅ |
| GPS | 🟡 NMEA chưa fix | 🟡 |
| Pin khi thức, tắt màn | ~30 mA | ~80 mA |
| Modem/RIL | 🟡 script `a70q-mainline-modem.sh` | 🟡 chưa SIM |

- Device package r76: watchdog tự reset khi treo, GPI DMA/I2C camera ung (gắn lại 884000.i2c),
  bàn phím BLE qua UHID, cảm ứng giữ PM QoS khi chạm.
- Cơ chế an toàn đã chứng minh: mainline chạy ở RECOVERY (BOOT giữ downstream đường lùi);
  2 lần hỏng 90 s liên tiếp → máy tự ở lại downstream; `a70q-boot-default mainline|downstream`
  để chọn. **Không bao giờ ghi image mainline vào BOOT** (bootloader áp DTBO downstream → treo logo).

### 1.2 Trạng thái máy điện thoại

- BOOT: downstream boot-r23 (`artifacts/downstream/boot-r23-downstream.img`); RECOVERY: image
  mainline mới nhất (`pmos/mainline/out/boot-mainline.img`, r76); USERDATA: rootfs pmOS
  (GPT sector 4096, pmOS_root/pmos_boot) — hoặc stock One UI nếu flash Windows đã làm.
- Kiểm nhanh: khởi động thường → pmOS; Volume Up + Power → mainline recovery test;
  Volume Down + Power → Download Mode. `adb shell cat /proc/cmdline` cho biết kernel đang chạy.
- Khôi phục từng trạng thái: `pmos/tools/flash.sh` (BOOT/VBMETA/DTBO/RECOVERY), stock =
  Odin trên Windows (files `artifacts/stock/` trên Windows hoặc tải lại SamFw SM-A705F XXV).

### 1.3 Máy dev

- **Mac mini M4** (sau dọn dẹp + decommission pmOS 2026-12-27): Docker trống
  (0 volume, 0 container) — user đã ngừng dùng pmOS. Đã xoá: container `a70q-repo`
  (APK server port 8099 cho phone pmOS), volumes `a70q-pmbwork` + `a70q-mainline` +
  `halium-src` (88 GB) + `a70q-ksrc` (14.5 GB), images `a70q-pmb`/`a70q-kbuild`/
  `halium-a70q:*`. Mọi thứ tái tạo được: Dockerfiles nằm trong repo
  (`pmos/pmb/Dockerfile`, `pmos/kernel/Dockerfile`), kernel downstream = clone
  `a70q-lineage/android_kernel_samsung_sm6150` (hoặc mirror crDroid), mainline =
  `pmos/mainline/build.sh`, blobs đã commit ở `artifacts/`.
  Lưu ý: phone pmOS không còn `apk upgrade` (repo server đã gỡ) — nếu cần lại:
  `docker build -t a70q-pmb pmos/pmb && docker run -d --name a70q-repo -p 8099:8099
  -v a70q-pmbwork:/w a70q-pmb` rồi nạp packages.
  Đĩa `out/` (ảnh test) + `backups/full/` (50 partition img + sha256) giữ nguyên.
  Image `dshots:latest` (desktop XFCE headless + fcitx5-unikey, không thuộc project
  này) — giữ lại, user tự quyết.
- **Windows**: Odin + SamFw stock rom + Samsung USB driver; có thể clone repo.
- **GitHub**: `h3nr1-d14z/a70q-pmos`, branch `main` — mọi commit đã push; `artifacts/`
  chứa kernel blobs + boot images đã build (không phụ thuộc volume).

---

## 2. Tài sản tái sử dụng cho OS mới

### 2.1 Chuỗi boot Samsung — bất biến, mọi OS phải tuân theo (kiến thức đắt nhất)

- Luồng: **XBL → ABL → sboot** load `BOOT` (kernel + ramdisk) + áp `DTBO` của downstream lên
  DTB trong kernel image. XBL/ABL không sửa được (signed, sẽ brick).
- Tham số boot.img đã xác minh hoạt động: header v1, pagesize 4096, kernel 64 MiB max,
  ramdisk ~4 MiB, tags 0x01e00000, `dtbo` là phân vùng riêng (10 MiB), cmdline **≤ 512 byte**
  (truncated âm thầm nếu vượt), `androidboot.boot_devices=soc/1d84000.ufshc` bắt buộc cho root.
- **Anti-rollback của sboot**: so sánh `os_version`/SPL trong header boot.img với floor đã ghi
  trên máy (LOS 22.2 ghi **15.0.0 / 2026-06**). OS mới phải set `--os_version 15.0.0
  --os_patch_level 2026-06` (hoặc cao hơn) trong mkbootimg, nếu không máy rớt thẳng Download Mode.
- AVB: flash kèm `vbmeta` với flags=2 (tắt verification) hoặc vbmeta-disabled
  (`artifacts/hw/` có cách generate); dtbo phải khớp panel thật (dtbo downstream r23) —
  dtbo sai/không có = màn hình không sáng, không fbcon.
- Các trạng thái thất bại đã map đầy đủ: sboot chối boot → rớt DM ngay; kernel chết sớm
  (< 1 s) → bootloop; panic với `panic=0` → freeze ở logo (ramdisk/misc vẫn còn dữ liệu).
- Cách flash đã chuẩn hoá: heimdall 1 session duy nhất (KHÔNG `detect` poll — mỗi lần
  open/close USB làm sboot thoát DM), `adb kill-server` trước, pin ≥ 50 %, flash trong
  ~10 giây đầu sau khi vào DM (timeout của sboot). Chi tiết: `ERRORS.md` C21–C24.

### 2.2 Kernel — lõi sẵn có của OS mới

- **Mainline 7.3.4-a70q** (volume `a70q-mainline`): tree Linux chính chủ + `sm6150-samsung-a70q.dts`
  tự viết + ~30 driver tự port (`pmos/mainline/*.c`: panel `samsung-s6e3fc2-ams670ta01`,
  touch `ist40xx`, camera `s5k4ha`/`s5kgd1`/`gc5035`, vân tay `fp5529`, PMIC `s2mpb03`,
  pin `a70q-battery.c`, campower) + patches 0001–0030 (đáng giá nhất cho OS mới:
  `0006 panic-log-on-screen`, `0002 boot-stage-markers`, `0003 initcall-index`,
  `0005 probe-history`, `0014 log3-splash-3-copy`, restart-reason + watchdog 0010–0013).
  Build: `pmos/mainline/build.sh`; đóng gói boot: `mkboot.sh` (có `ROOTFS=1` switch_root
  vào rootfs pmOS sẵn).
- **Downstream lineage-22.2 4.14** (volume `a70q-ksrc`): nguồn tham khảo toàn bộ driver
  Samsung (kgsl GPU, audio ADSP/UCM, BT H4 + WCN3988, sensor FastRPC, modem MDM, camera
  HAL path) — khi OS mới cần cách đặt cấu hình thanh ghi/IP thật của Qualcomm.
- Defconfig hiện hành: `pmos/mainline/a70q.config` (mainline, đã bật DEVTMPFS, fbcon, ramoops,
  venus, libcamera, GPI DMA…) + `artifacts/mainline/config` (snapshot r76).

### 2.3 Userspace / thành phần OS

- pmaports device: `pmos/pmaports/device/` (`device-samsung-a70q`, `linux-samsung-a70q`,
  `linux-samsung-a70q-mainline` — APKBUILD đầy đủ) + volume `a70q-pmbwork`.
- GPU: Mesa turnip với **backend kgsl** (không cần DRM msm!) — `pmos/mesa/` + packages
  `mesa-vulkan-freedreno-kgsl`; GL = Zink trên Vulkan; wlroots patch
  `WLR_DISPLAY_ONLY_DRM` để render trên dumb buffer SDE (pmOS/gpu-compositor).
  Lộ trình GPU mainline: `GPU-PORT.md`.
- Audio: ADSP boot service + UCM cho PipeWire (`pmos/` device package); jack kcontrol
  patch kernel `0008/r18`.
- Bluetooth: `a70q-btinit` (nạp firmware WCN3988 ở userspace, H4 + HCIUART) — binaries
  `artifacts/hw/`, nguồn `pmos/bluetooth/`.
- Initramfs tooling (dùng lại gần như nguyên xi cho OS mới): dựng USB gadget ECM/RNDIS,
  DHCP 172.16.42.x, telnetd debug, dump dmesg vào partition misc (sda10) làm hộp đen,
  `switch_root` vào GPT sector 4096 qua loop offset. Nguồn: `pmos/pmaports` initramfs hooks
  + `out/minimal-initramfs*.gz` + `patches/initramfs/`.
- Sxmo utilities (độ sáng, đèn pin, rung), sensor registry FastRPC, `a70q-wlroots.sh`.
- Flash/debug scripts: `pmos/tools/flash.sh`, `bootimg.py`/`dtboimg.py` (đóng gói/đọc
  boot+dtbo bằng python thuần — sẵn sàng cho OS mới), `remote-test.sh` (vòng test tự động
  qua SSH + dd vào RECOVERY + reboot-mode — không cần Download Mode!), `memprobe.py`
  (phân tích bit-flip DRAM), `log3` đa số 3 bản sao ở vùng splash `0x9ce00000` — các công
  cụ bring-up này là tài sản lớn nhất khi d_ll OS mới (máy không có UART).

### 2.4 Firmware blobs (đã xác minh load được)

- GPU: `a612_zap.mbn` + GMU (`a612_gmu`) từ `/vendor/firmware_mnt/image` (stock) — turnip-kgsl
  cần zap; freedreno DRM cần cả GMU.
- BT: WCN3988 (`btfw32` / `btusb` firmware) — được `a70q-btinit` nạp từ `/lib/firmware`.
- WiFi wcn3990: firmware trong rootfs (mainline đã chạy WiFi/hotspot ✓ — file nằm trong
  pmaports device firmware package).
- Modem: mba/modem/pris từ vendor mount (script `a70q-mainline-modem.sh` có đường dẫn đầy đủ).

### 2.5 artifacts/ — blobs dùng được ngay

```
artifacts/mainline/    Image.gz (r76), config, System.map, modules.tar.gz, boot-mainline.img
artifacts/downstream/  boot-r23-downstream.img
artifacts/halium/      halium-boot.img (tham khảo phase cũ)
artifacts/hw/          pit.txt (bản đồ partition đầy đủ), last_kmsg.txt,
                       a70q-btinit, a70q-btprobe
```

### 2.6 Bản đồ phần cứng (SM6150 / talos, đã xác minh trên máy)

| Ngoại vi | IP | Mainline | Downstream | Ghi chú cho OS mới |
|---|---|---|---|---|
| Màn hình | S6E3FC2 AMOLED + DSI | panel driver đã port (r51+) | ✅ | simpledrm dùng được ngay từ stage đầu |
| Cảm ứng | IST40XX | `ist40xx.c` đã port | ✅ | cần PM QoS khi chạm (r75) |
| GPU | Adreno 612 (a6xx) | ❌ patch 1004 chờ bật | kgsl ✅ | turnip-kgsl chạy không cần mainline GPU |
| Video | venus | ✅ | ❌ | chỉ mainline |
| Camera | 4 cam (s5k4ha, s5kgd1, gc5035, imx582?) | libcamera 🟡 | cần HAL | autofocus chưa |
| WiFi/BT | wcn3990 / WCN3988 | WiFi ✅, BT 🟡 | ✅/✅ | BT init userspace |
| Audio | ADSP + wsa8815 | 🟡 (SoundWire patches-off) | ✅ | patches-off/0024–0033 là điểm rơi |
| Pin/PMIC | s2mpb03 + campower | driver đã port | ✅ | |
| UFS | 1d84000.ufshc | ✅ | ✅ | root_devices cmdline bắt buộc |
| Modem | MDM + RIL | script | 🟡 | không cần nếu không SIM |
| Sensors | FastRPC ADSP | 🟡 iio-sensor-proxy | ✅ | xoay tay chạy; auto cần registry |

---

## 3. Bài học sống còn cho OS mới (rút từ `ERRORS.md` C1–C60, 6 tháng debug)

1. **sboot anti-rollback** (C12): floor 15.0.0/2026-06 — mọi boot.img OS mới phải set đủ.
2. **cmdline ≤ 512 byte** (C16/C17): truncated âm thầm; `$` trong Makefile phải `$$`.
3. **Samsung kernel = DEVTMPFS tắt mặc định** (C20): mọi kernel/ramdisk phải bật
   `CONFIG_DEVTMPFS=y` + `DEVTMPFS_MOUNT=y` — không có `/dev` thì init chết ngay.
4. **gcc-wrapper Samsung là Python 2** (C15 chuỗi): container python3-only phải patch
   (hoặc dùng downstream lineage-22.2 đã xử lý sẵn).
5. **binutils ≥ 2.36 aarch64**: link vmlinux 4.14 cần `--no-apply-dynamic-relocs`
   (dangerous relocation ksymtab) — Linux mới không cần nhưng nhớ khi dùng toolchain mới.
6. **USB gadget RX bug 4.14** (C29) + **loop sector 4K** (C34/C35) + **systemd ≥ 5.4 crash**
   (C31): rootfs GPT sector 4096 → loop phải `fdisk -b 4096`.
7. **DRAM bit-flip qua cold reset** (pmos/mainline README): pstore/ramoops KHÔNG tin được trên
   máy này sau hard reset → log3 3 bản sao + đa số bit (`memprobe.py log3`) ở vùng splash
   `0x9ce00000` (sau fb 1080×2400) — thiết kế hộp đen cho OS mới theo mẫu này.
8. **restart-reason "dính" recovery**: ghi IMEM `0x146aa65c` = 0 + PMIC `SOFT_RB_SPARE`
   `0x88f` bit 7:1 = 0x14 khi boot thường (patch 0011) — OS mới phải làm tương tự nếu dùng
   RECOVERY làm slot thứ hai.
9. **Watchdog APSS bite 60 s** (r76) + sysrq safety-fd — lưới an toàn cho mọi kernel test.
10. **USB/macOS** (C21–C24): `adb kill-server`, KHÔNG detect-poll, 1 heimdall session, pin đủ,
    tránh hub cổng front, cáp data thật; Windows: Odin ổn định hơn cho flash lớn.
11. **Build/KVM**: build trong Docker amd64/arm64; toolchain era-đúng; gcc-9 cần vá 3 cụm
    Samsung (audio -Werror, IPA debugfs VLA, memshare type) — pattern trong `ERRORS.md` C15
    + `patches/` phase cũ (git log 2026-11-12).

---

## 4. Ba lộ trình "OS mới toanh" — đánh đổi

### Lộ trình A — Distro riêng trên kernel mainline 7.3.4-a70q (khuyến nghị, tuần–tháng)

Kernel đã chạy mọi hardware chính; làm lại từ dưới userspace: initramfs tự thiết kế
(dùng framework hooks hiện có) → init tự viết (C, busybox hoặc hệ riêng) → tự định nghĩa
hệ thống package/ABI → desktop tự chọn (giữ turnip-kgsl + wlroots nếu muốn GUI sớm).
"OS mới toanh" nhất mà vẫn giữ GPU/firmware/camera/video đã chạy.

### Lộ trình B — Linux kernel + toàn bộ userspace từ đầu (tháng)

Giống A nhưng không dùng Alpine/pmOS packages: init từ đầu, fs layout riêng, tự build mọi
thành phần (musl + busybox + sway/wlroots hoặc tự viết compositor). Kernel + firmware +
initramfs tái dùng 100 %. Cần bộ toolchain cross (docker `a70q-mainline` có sẵn).

### Lộ trình C — Hobby kernel từ đầu, không Linux (nhiều tháng–năm, thực tế nhất là ở mức console)

Bắt đầu ở EL1 với XBL/ABL nạp boot.img (chuỗi boot bất biến vẫn giữ); thứ tự bring-up đã
chứng minh bởi patches 0001–0010: framebuffer (simpledrm/lịch của SDE trong dts) → panic/
log-on-screen → input → UFS (viết lại driver từ nguồn downstream làm tài liệu thanh ghi) →
USB gadget → GPU/BT/WiFi phải viết lại stack (không có shortcut ngoài đọc nguồn kernel).
Dùng log3/memprobe làm công cụ debug từ ngày đầu (máy không UART).

### Điểm bắt đầu chung (cả 3 lộ trình)

1. `git clone git@github.com:h3nr1-d14z/a70q-pmos.git` (docs + scripts + patches + artifacts).
2. Volume kernel: export từ Mac (`docker volume export a70q-mainline`) hoặc build lại từ
   `build.sh` (mọi script idempotent).
3. Test kernel mới chỉ ở RECOVERY (`remote-test.sh` — không cần DM, 5 vòng tự động đã chứng minh).
4. Đọc `pmos/mainline/README.md` cho vòng test + `ERRORS.md` khi gặp lỗi — gần như mọi
   lỗi tưởng mới đã có mục riêng.

---

## 5. Thứ tự bring-up OS mới (đã chứng minh bằng chính dự án này)

```
boot.img đúng chuẩn (anti-rollback + dtbo + cmdline)   ← 2.1
→ kernel boot + simpledrm/fbcon + panic-on-screen (0006)   ← nhìn thấy thay vì đoán
→ boot-stage markers + log3 hộp đen (0002/0014)            ← không UART vẫn debug được
→ UFS + rootfs (GPT 4K + loop)                              ← C34/C35
→ USB gadget ECM + SSH                                      ← C29
→ input (touch IST40xx / BLE UHID)                          ← r75
→ GPU: turnip-kgsl trước (không cần mainline)               ← C47
→ WiFi/BT (wcn3990 + a70q-btinit)                           ← C59
→ audio (ADSP + UCM), sensors, camera, video, modem         ← r15–r76
```

Mỗi mũi tên đều đã có tài liệu + patch + lỗi tương ứng — OS mới đi lại đường này nhanh hơn
rất nhiều lần so với lần đầu (6 tháng → vài tuần cho lộ trình A).
