# Kênh Báo Cáo Plugin: TuTienTienNgoc (server2_01e721c5)

- **Mã kênh (Unit ID)**: `tutientienngoc`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `TuTienTienNgoc-1.0.0.jar`
- **Nhóm chức năng**: Kinh tế tiền tệ đặc biệt - Cửa hàng đan dược và phần thưởng mốc tháp
- **Trạng thái**: Đã kiểm tra xong toàn bộ 5 file dữ liệu trong plugins/TuTienTienNgoc và đối chiếu chéo với các plugin liên quan trên server2_01e721c5; không đọc được descriptor bên trong TuTienTienNgoc-1.0.0.jar do lỗi buffer khi quét JAR.

## 1. Vai Trò & Tóm Tắt
Plugin nội bộ quản lý đơn vị tiền tệ Tiên Ngọc, cửa hàng mua sử dụng Đan Tiên Ngọc (Tụ Khí, Trúc Cơ, Tu Vi), bộ đếm thời gian buff thực luyện và phần thưởng mốc leo tháp trên server Purpur 1.21.11.

## 2. Dùng Cho Việc Gì Trong Gameplay
TuTienTienNgoc là plugin quản lý tiền tệ đặc biệt Tiên Ngọc, cửa hàng mua bán các loại Đan Tiên Ngọc hỗ trợ tu luyện và đột phá, bộ đếm hạn mức sử dụng theo ngày/tuần, bộ đếm thời gian buff Tụ Khí Đan thực luyện, và ghi nhận phần thưởng mốc (capstone) gắn với tiến trình Leo Tháp (tutien/tower-1). Tiên Ngọc đóng vai trò đơn vị tiền tệ trung gian giữa hoạt động Leo Tháp, gói nạp/donate và hệ thống đan dược cao cấp.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Giao diện xem trước vật phẩm (plugins/TuTienTienNgoc/gui/item-preview.yml): sử dụng mẫu item.name '{name}', hide-vanilla: false, giữ nguyên tên MMOItems TYPE:ID và lore gốc qua placeholder {lore}, kèm 2 dòng bổ sung hiển thị giá '<#FFB833>{price} Tiên Ngọc' và số lượng còn lại '<aqua>{remaining}'.
- Lịch sử giao dịch theo tài khoản (plugins/TuTienTienNgoc/accounts/<uuid>.yml): lưu dưới khóa transactions theo từng mã UUID giao dịch với các trường kind (BUY hoặc USE), pill (TU_KHI, TRUC_CO, TU_VI, TU_VI_PLUS), amount, week, day, state (COMPLETE), time (epoch ms), và các trường bổ sung ở bản ghi mới hơn gồm cost (10 với TU_KHI, 50 với TU_VI_PLUS) và unlock-stage (0 hoặc 1).
- Theo dõi hạn mức sử dụng theo ngày và tuần (uses.daily, uses.weekly): ghi nhận số lần đã dùng đan dược trong file tài khoản, ví dụ trong be57bbf3-acb5-3f4d-b13d-5a288d5e8859.yml có uses.daily.'2026-11-10': 1 và uses.weekly.'2026-11-09': 1.
- Đếm thời gian buff Tụ Khí Đan (tu-khi.remaining-seconds): lưu số giây hiệu lực còn lại cho từng người chơi (ghi nhận 1788.0 giây trong tài khoản be57bbf3-acb5-3f4d-b13d-5a288d5e8859.yml).
- Phần thưởng mốc đặc biệt (capstones.free): lưu trạng thái nhận skin pet tháp theo nguồn tiến trình, ghi nhận trong 2 tài khoản a95a4d43-529a-3916-ba7e-28d3776f1185.yml và adaa15a2-b60c-3452-85e1-f374612c9458.yml với skin: BP_THAP_KIM_LONG, state: READY, source: tutien/tower-1/<uuid>/free:30.
- Phạm vi cấu hình hiện tại trong thư mục plugins/TuTienTienNgoc chỉ có 5 file .yml (tổng 4003 bytes: 4 file trong accounts/ và 1 file gui/item-preview.yml), không có file config.yml, messages.yml hay file định nghĩa danh mục shop riêng.

## 4. Lệnh & Quyền Chính
- /tienngoc: được hiển thị gợi ý trên scoreboard trong plugins/TAB/config.yml để người chơi kiểm tra hoặc thao tác với tiền tệ Tiên Ngọc.
- /tienngoc give <player> <so_luong>: được gọi qua console bởi các gói quà LIMITED_THAP_500 (1000), LIMITED_THAP_1000 (2000), LIMITED_THAP_2000 (4000) và LIMITED_THAP_4000 (8000) trong plugins/MMOItems/item/consumable.yml.
- /shoptienngoc: được NPC NPC_TIEN_NGOC_BICANH6 trong plugins/FancyNpcs/npcs.yml thực thi dưới danh nghĩa người chơi khi tương tác.
- Quyền unlock.bicanh6: được cấu hình tại NPC NPC_TIEN_NGOC_BICANH6 trong plugins/FancyNpcs/npcs.yml (action need_permission) trước khi cho phép chạy lệnh shoptienngoc.
- Danh sách lệnh và permission khai báo trong descriptor của TuTienTienNgoc-1.0.0.jar chưa trích xuất được do lỗi đọc file JAR (error: unpack requires a buffer of 32 bytes).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu item-preview.yml: mẫu giao diện xem trước món hàng trong shop Tiên Ngọc, hiển thị tên vật phẩm gốc, lore gốc, giá bán tính bằng Tiên Ngọc và số lượt còn lại.
- TU_KHI_DAN_TIEN_NGOC (Tụ Khí Đan - MMOItems DAN_DUOC_CONSUMABLE, mã giao dịch TU_KHI, giá ghi nhận 10 Tiên Ngọc, unlock-stage 0): tăng tu vi tu luyện x1,30 trong 30 phút thực luyện (ngừng tu luyện hoặc offline sẽ dừng đếm, không cộng dồn).
- TU_KHI_DAN_TIEN_NGOC_CAO_CAP (Tụ Khí Đan + - MMOItems DAN_DUOC_CONSUMABLE): tăng tu vi tu luyện x1,60 trong 45 phút thực luyện, không cộng dồn với Tụ Khí Đan thường.
- TRUC_CO_DAN_TIEN_NGOC (Trúc Cơ Đan - MMOItems DAN_DUOC_CONSUMABLE, mã giao dịch TRUC_CO): tạo lá chắn bằng 50% máu tối đa, chỉ hấp thụ lôi kiếp trong 1 lượt đột phá.
- TRUC_CO_DAN_TIEN_NGOC_CAO_CAP (Trúc Cơ Đan + - MMOItems DAN_DUOC_CONSUMABLE): tạo lá chắn bằng 80% máu tối đa, chỉ hấp thụ lôi kiếp trong 1 lượt đột phá.
- TU_VI_DAN_TIEN_NGOC (Tu Vi Đan - MMOItems DAN_DUOC_CONSUMABLE, mã giao dịch TU_VI): nhận ngay 5% đoạn tu vi tới mốc kế tiếp, giới hạn tối đa 1 viên/ngày và 3 viên/tuần.
- TU_VI_DAN_TIEN_NGOC_CAO_CAP (Tu Vi Đan 10% - MMOItems DAN_DUOC_CONSUMABLE, mã giao dịch TU_VI_PLUS, giá ghi nhận 50 Tiên Ngọc, unlock-stage 1): nhận ngay 10% đoạn tu vi tới mốc kế tiếp, dùng chung hạn mức 1 viên/ngày và 3 viên/tuần với Tu Vi Đan thường.
- BP_THAP_KIM_LONG (Kim Long Trấn Tháp - MMOItems PET_SKIN, PLAYER_HEAD, max-health 1500.0, pve-damage 60.0, dan-duoc-tuvi-bonus 10.0%): skin pet thưởng mốc 30 Free của Battlepass/Tower-1 được theo dõi qua mục capstones.free trong tài khoản TuTienTienNgoc.

## 6. Liên Kết Hệ Sinh Thái Plugin
- MMOItems: liên kết với 6 vật phẩm Đan Tiên Ngọc trong plugins/MMOItems/item/dan_duoc_consumable.yml, 4 túi quà LIMITED_THAP_* trong plugins/MMOItems/item/consumable.yml (gọi lệnh tienngoc give), và pet skin BP_THAP_KIM_LONG trong plugins/MMOItems/item/pet_skin.yml. Ngoài ra item-preview.yml sử dụng trình giữ nguyên tên và lore của MMOItems TYPE:ID.
- TAB & PlaceholderAPI: hiển thị số dư Tiên Ngọc lên scoreboard (skyblock và default trong plugins/TAB/config.yml) qua placeholder %tienngoc_formatted%.
- FancyNpcs: NPC NPC_TIEN_NGOC_BICANH6 (Ngọc Thương - Tiên Ngọc, loại VILLAGER, đặt tại thế giới Dungeon tọa độ x=5905.7, y=60.0, z=6019.7) kiểm tra quyền unlock.bicanh6 và mở cửa hàng bằng lệnh shoptienngoc.
- TuTienDonateShop & DeluxeMenus: các gói bundle_500, bundle_1000, bundle_2000, bundle_4000 (hiển thị trong shopxu.yml và TuTienDonateShop/config.yml) phân phối 1000, 2000, 4000 và 8000 Tiên Ngọc.
- RozenDungeon & FancyHolograms: trong plugins/RozenDungeon/dungeons/thap.yml và plugins/FancyHolograms/holograms.yml có mô tả phần thưởng Tiên Ngọc ở mốc mỗi 5 tầng tháp (40%, 5-10 Tiên Ngọc).
- TurtlePremiumShop: khu vực tower-gacha (Leo Tháp - Trấn Tháp Các) sử dụng tiền tệ custom: TIEN_NGOC với chi phí 100 cho x1 và 1000 cho x10, pity 200, quay trang bị đạo phẩm/thần phẩm dòng TT_THAP_*. Cần phân biệt hệ thống tiền tệ ảo này với vật phẩm vật lý MATERIAL:TIEN_NGOC trong MMOItems/item/material.yml (nguyên liệu Tiên Phủ cấp 12 của TurtleIsland).

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc descriptor JAR (unpack requires a buffer of 32 bytes): không trích xuất được plugin.yml hay paper-plugin.yml, tên main class, danh sách depend/softdepend, lệnh và permission từ TuTienTienNgoc-1.0.0.jar. Cần kiểm tra lại tính toàn vẹn của file JAR trên server thực tế.
- Thiếu file cấu hình gameplay trong thư mục plugin: plugins/TuTienTienNgoc không có config.yml, messages.yml hay file danh sách shop. Các thông số như giá bán (10 hoặc 50 Tiên Ngọc), mốc mở khóa (unlock-stage), hạn mức ngày/tuần, hay danh sách vật phẩm trong shop có dấu hiệu được hardcode bên trong mã nguồn JAR hoặc lưu ở vị trí khác, gây khó khăn khi điều chỉnh cân bằng kinh tế mà không biên dịch lại plugin.
- Không thấy trường lưu số dư Tiên Ngọc trong accounts/*.yml: cả 4 file YAML chỉ lưu transactions, uses, tu-khi và capstones. Số dư ví của người chơi có thể đang lưu trong cơ sở dữ liệu riêng không xuất hiện trong snapshot .yml hoặc do một hệ thống khác quản lý. Cần xác minh nguồn lưu trữ balance để tránh mất dữ liệu khi backup hoặc migrate.
- Lệch cấu trúc dữ liệu giao dịch giữa các ngày: bản ghi ngày 2026-11-10 (be57bbf3-acb5-3f4d-b13d-5a288d5e8859.yml) không có trường cost và unlock-stage, trong khi bản ghi ngày 2026-11-11 (a70b0616-a3bd-3389-b26d-5545dc683741.yml) có thêm 2 trường này. Cần đảm bảo plugin xử lý an toàn các bản ghi cũ thiếu trường khi đọc lịch sử.
- Rủi ro phình to file YAML và I/O theo UUID: mỗi thao tác BUY và USE đều ghi thêm một node UUID mới vào danh sách transactions trong accounts/<uuid>.yml (ví dụ 11 giao dịch trong 1 ngày đã tạo file 2295 bytes), kèm cập nhật trường tu-khi.remaining-seconds. Nếu ghi file đồng bộ trên main thread hoặc không dọn dẹp giao dịch cũ, có thể gây nghẽn I/O khi lượng người chơi lớn.
- Kiểm soát truy cập cửa hàng: NPC_TIEN_NGOC_BICANH6 kiểm tra quyền unlock.bicanh6 trước khi gọi /shoptienngoc. Nếu lệnh /shoptienngoc không kiểm tra quyền này ở phía plugin TuTienTienNgoc, người chơi chưa mở khóa Bí Cảnh 6 vẫn có thể gõ trực tiếp lệnh để mở shop.
