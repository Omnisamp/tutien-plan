# Sổ Tay Vận Hành Quản Trị Server 1 - Tu Tiên V4

Tài liệu kỹ thuật dành cho đội ngũ quản trị viên vận hành Server 1 (`clean_build_s1`, Purpur 1.21.11). Toàn bộ đường dẫn và câu lệnh dưới đây bám sát cấu trúc thực tế trên máy chủ.

---

## 1. Thêm Skin Vũ Khí 2D (64x64) hoặc 3D Mới

Hệ thống Vũ Khí Bản Mệnh (`/vukhi`) quản lý ngoại hình tập trung qua cấu hình `TuTienCore/skins-40.yml` kết hợp tài nguyên gói Nexo.

### Đường dẫn cần thao tác
- Danh mục Skin Vũ Khí: `plugins/TuTienCore/skins-40.yml`
- Khai báo vật phẩm Nexo: `plugins/Nexo/items/tutien_phase4_honphien_skins.yml` (hoặc tệp item skin chuyên biệt)
- Ảnh texture 2D 64x64 PNG: `plugins/Nexo/pack/assets/minecraft/textures/item/<ten_skin>.png`
- Mô hình 3D JSON / Blockbench: `plugins/Nexo/pack/assets/minecraft/models/item/<ten_skin>.json`

### Quy trình thêm Skin mới
1. Đặt tệp PNG 64x64 (cho Skin 2D) hoặc JSON + texture (cho Skin 3D) vào thư mục gói tài nguyên Nexo tương ứng.
2. Khai báo `model-key` tương ứng trong thư mục `plugins/Nexo/items/`.
3. Thêm mục mới vào `plugins/TuTienCore/skins-40.yml`:
   - `class-id`: chọn một trong 5 hệ phái (`kiemtien`, `voanh`, `vanphap`, `linhduoc`, `bathe`).
   - `acquire-group`: `free_2d` (cày Ngân Lượng), `gacha_2d` (Hòm Ngoại Hình / Chiến Lệnh), hoặc `donate_3d` (mua bằng Tiên Ngọc - `points-cost`, giữ `vault-cost: 0`).
   - `model-key`: trùng khớp chính xác ID vật phẩm bên Nexo.
4. Nạp lại gói tài nguyên và cấp thử cho nhân vật kiểm thử:
```text
/nexo reload all
/tt admin reload
/vukhi grantskin <ten_nguoi_choi> <ma_skin>
```
5. Nếu muốn đưa Skin 2D mới vào rương Gacha, thêm vào `plugins/HexoCrates/crates/tt_ngoai_hinh.yml` kèm lệnh `vukhi grantskin %player% <ma_skin>` và `baohiem admin addroll %player% 1`, sau đó chạy `/hexocrates reload`.

---

## 2. Thêm Quái hoặc Boss 3D (MythicMobs + ModelEngine)

Tất cả quái thường và Boss 24 Khu Vực đều được liên kết giữa MythicMobs và mô hình 3D của ModelEngine.

### Đường dẫn cần thao tác
- Tệp mô hình Blockbench (`.bbmodel`): `plugins/ModelEngine/blueprints/<ten_model>.bbmodel`
- Khai báo Quái / Boss MythicMobs: `plugins/MythicMobs/Mobs/<nhom_quai>.yml`
- Kỹ năng Quái / Boss: `plugins/MythicMobs/Skills/<nhom_skill>.yml`
- Bảng rơi vật phẩm (DropTable): `plugins/MythicMobs/DropTables/<nhom_drop>.yml`
- Điểm hồi sinh (Spawner 24 Khu): `plugins/MythicMobs/Spawners/<ten_spawner>.yml`

### Quy trình triển khai Mob/Boss 3D
1. Chép tệp `.bbmodel` (đã kiểm tra không trùng mặt, không lệch tâm) vào `plugins/ModelEngine/blueprints/`.
2. Biên dịch mô hình và đồng bộ gói tài nguyên:
```text
/meg reload
/nexo reload pack
```
3. Khai báo Mob trong `plugins/MythicMobs/Mobs/` có gắn kỹ năng `model{mid=<ten_model>;n=false} @self ~onSpawn`, cấu hình máu, sát thương và `Drops:` trỏ đúng DropTable thảo dược của khu vực.
4. Nạp lại MythicMobs và triệu hồi kiểm tra trực tiếp tại khu vực an toàn:
```text
/mm reload
/mm mobs spawn <ma_mob> 1
```
5. Kiểm tra console đảm bảo không phát sinh cảnh báo thiếu bone hoặc thiếu DropTable trước khi mở Spawner.

---

## 3. Mở Sự Kiện Cuối Tuần x2 Tỷ Lệ Rơi Thảo Dược (Herb Drop)

Tỷ lệ rơi Thảo Dược Luyện Đan 24 Khu Vực gốc nằm trong dải `0.08%` (Khu 01) đến `0.015%` (Khu 24) và được khuếch đại bởi 4 phù phép Phú Quý (`#33, #37, #45, #54`).

### Đường dẫn cấu hình
- Cấu hình Luyện Đan 24 Khu: `plugins/TuTienCore/alchemy-24zones.yml`
- Tham số nền: `settings.base-herb-drop-chance` (giá trị chuẩn ngày thường: `0.14`)
- Bảng Phù Phép Phú Quý: `plugins/TuTienCore/enchants-90.yml`

### Quy trình bật / tắt sự kiện x2 cuối tuần
1. Trước giờ mở sự kiện (ví dụ 18:00 Thứ Sáu):
   - Sao lưu nhanh tệp `plugins/TuTienCore/alchemy-24zones.yml` thành `alchemy-24zones.yml.bak`.
   - Tăng gấp đôi giá trị `settings.base-herb-drop-chance` từ `0.14` lên `0.28` (giữ nguyên `max-stack-seconds: 21600`).
2. Nạp lại cấu hình TuTienCore và thông báo toàn máy chủ:
```text
/tt admin reload
/broadcast [Sự Kiện Cuối Tuần] Đã kích hoạt x2 tỷ lệ rơi Thảo Dược Luyện Đan trên toàn bộ 24 Khu Vực!
```
3. Sau khi kết thúc sự kiện (23:59 Chủ Nhật):
   - Khôi phục `settings.base-herb-drop-chance` về lại `0.14`.
   - Chạy lại `/tt admin reload` và xác nhận bằng lệnh kiểm tra drop thực tế.

---

## 4. Phát Hành Phiếu Quà Tặng (Gift Vouchers) & Quản Trị Shop 6H

### Phiếu Quà Tặng giao dịch được (`/ah` & `/trade`)
Tệp nguồn: `plugins/Skript/scripts/tutien-gift-vouchers.sk`

Danh sách mã phiếu hợp lệ:
- `voucher_battlepass`: Kích hoạt Chiến Lệnh Cao Cấp (499 Tiên Ngọc).
- `voucher_bundle_tanthu`: Gói Tân Thủ Khởi Hành.
- `voucher_bundle_chiton`: Gói Chí Tôn Tu Tiên.
- `voucher_discount_10`, `voucher_discount_20`, `voucher_discount_30`: Phiếu Giảm Giá 10%, 20%, 30% cho lượt mua kế tiếp tại `/pshop`.

Câu lệnh quản trị (quyền `tutien.voucher.admin` hoặc Console):
```text
/ttvoucher list
/ttvoucher give <ten_nguoi_choi> voucher_battlepass 1
/ttvoucher give <ten_nguoi_choi> voucher_bundle_tanthu 1
/ttvoucher give <ten_nguoi_choi> voucher_bundle_chiton 1
/ttvoucher give <ten_nguoi_choi> voucher_discount_20 1
```
Mọi thao tác phát hành và sử dụng phiếu đều được ghi vết vào nhật ký `plugins/Skript/logs/tutien_vouchers.log`. Phiếu được bảo vệ bằng chữ ký lore `[TT-VOUCHER:<id>]`, Custom Model Data (`9101..9106`), khóa chống bấm kép 2 giây, chặn đổi tên tại Đe Rèn (Anvil) và luôn trừ 1 phiếu trước khi trao thưởng.

### Quản trị Shop 6H (`/pshop`)
- Cấu hình giao diện: `plugins/zMenu/inventories/tutien_pshop.yml`
- Bộ xoay vòng 6 giờ & mã giảm giá: `plugins/Skript/scripts/tutien-pshop-rotation.sk`
- Lệnh kiểm tra và xoay vòng thủ công (quyền `tutien.pshop.admin`):
```text
/ttpshop status
/ttpshop rotate
```

### Quản trị Bảng Xếp Hạng Tháng (`/topthang`) & Hologram Spawn
- Cấu hình thưởng 4 bảng (Top Nạp, Top Lực Chiến, Top Cảnh Giới, Top Boss): `plugins/TurtleMonthlyTop/config.yml`
- 4 bảng Hologram Vinh Danh Top 1-3 tại `spawn`: `plugins/FancyHolograms/holograms.yml` (`TOP_VinhDanh_Thang_Nap`, `TOP_VinhDanh_Thang_LucChien`, `TOP_VinhDanh_Thang_CanhGioi`, `TOP_VinhDanh_Thang_Boss`).

---

## 5. Quy Trình Nạp Lại Cấu Hình (Reload) An Toàn

Tuyệt đối KHÔNG dùng `/reload` hoặc `/reload confirm` của Bukkit vì sẽ gây rò rỉ bộ nhớ, mất đồng bộ dữ liệu SQLite và lỗi listener. Chỉ reload từng plugin theo thứ tự phụ thuộc từ lõi ra giao diện:

1. **Lõi Tu Tiên & Kinh Tế**:
```text
/tt admin reload
/bpa reload
```
2. **Hòm Gacha & Quái 3D**:
```text
/hexocrates reload
/mm reload
```
3. **Giao Diện Menu & Hologram**:
```text
/zm reload
/hologram reload
```
4. **Kịch Bản Skript (Voucher, Shop 6H, Warp)**:
```text
/sk reload tutien-gift-vouchers.sk
/sk reload tutien-pshop-rotation.sk
/sk reload tutien-warp-zones.sk
```
5. **Gói Tài Nguyên (chỉ chạy khi đổi texture/model)**:
```text
/nexo reload all
```

Sau mỗi lần reload, kiểm tra ngay nhật ký `logs/latest.log` để xác nhận không có ngoại lệ (Exception) và kiểm tra `/tps` đảm bảo giữ ổn định 20.0 TPS.

---

## 6. Quy Trình Sao Lưu & Khôi Phục SFTP (Backup / Restore)

Lưu ý bảo mật: không bao giờ lưu mật khẩu SFTP, khóa API hoặc webhook trực tiếp trong tệp cấu hình YAML hoặc tài liệu dùng chung. Luôn dùng SSH key hoặc biến môi trường cục bộ từ máy quản trị.

### Danh mục bắt buộc sao lưu hàng ngày
1. Cơ sở dữ liệu người chơi:
   - `plugins/TuTienCore/simulator.db` và `plugins/TuTienCore/bound_weapons.db` (kèm tệp `-wal`, `-shm` nếu đang chạy, hoặc thực hiện `sqlite3 .backup` để có bản chụp sạch).
   - `plugins/LuckPerms/` (dữ liệu phân quyền & khóa một lần `mocnap.tutien.danhan.*`, `tutien.bundle.*`).
   - `plugins/PlayerPoints/` và `plugins/Essentials/userdata/`.
   - `plugins/Skript/variables.csv` (trạng thái phiếu giảm giá, chu kỳ Shop 6H).
2. Cấu hình vận hành:
   - `plugins/zMenu/inventories/`, `plugins/zMenu/patterns/`, `plugins/HexoCrates/crates/`, `plugins/TurtleBattlePass/`, `plugins/TurtleMonthlyTop/`, `plugins/FancyHolograms/holograms.yml`, `plugins/Skript/scripts/`.
3. Thế giới: `spawn/`, `tutien_zones/`, `tutien_bicanh/`, `Dungeon/`.

### Quy trình sao lưu an toàn (không ngắt kết nối đột ngột)
1. Tắt ghi đĩa tạm thời trước khi nén bản chụp thế giới:
```text
/save-all flush
/save-off
```
2. Tạo gói nén theo mốc thời gian (UTC+7) trên máy chủ và tải về kho lưu trữ ngoại vi qua SFTP/rsync bằng SSH key:
```bash
TS=$(date +%Y%m%d_%H%M%S)
tar -czf /var/backups/s1_tutien_${TS}.tar.gz \
  plugins/TuTienCore/*.db plugins/zMenu/ plugins/HexoCrates/crates/ \
  plugins/TurtleBattlePass/ plugins/TurtleMonthlyTop/ \
  plugins/FancyHolograms/holograms.yml plugins/Skript/scripts/ plugins/Skript/variables.csv
```
3. Bật lại tự động lưu thế giới ngay sau khi chụp xong:
```text
/save-on
```

### Quy trình khôi phục (Restore) khi có sự cố
1. Thông báo bảo trì trước 3 phút, chạy `/save-all flush`, sau đó dừng tiến trình Purpur gọn gàng bằng lệnh `stop` trong console.
2. Lưu một bản dự phòng của thư mục hiện tại trước khi ghi đè (`mv plugins/TuTienCore plugins/TuTienCore.pre_restore`).
3. Giải nén gói sao lưu sạch vào đúng thư mục gốc máy chủ và kiểm tra quyền sở hữu tệp (`chown`/`chmod`).
4. Khởi động lại Purpur, kiểm tra `logs/latest.log` xác nhận 0 lỗi YAML, 0 lỗi cơ sở dữ liệu, kiểm thử 1 lượt `/menu`, `/pshop`, `/baohiemgui`, `/bp` trước khi mở whitelist cho người chơi.
