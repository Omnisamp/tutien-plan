# Kênh Báo Cáo Plugin: NguyetCung (server2_01e721c5)

- **Mã kênh (Unit ID)**: `nguyetcung`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `NguyetCung-1.0.0.jar`
- **Nhóm chức năng**: Plugin nội tại trang bị và hỗ trợ giao tranh (Tu Tiên / MMOItems)
- **Trạng thái**: Hoàn tất audit cấu hình thực tế của plugin NguyetCung và đối chiếu liên kết với TuTienCore, MMOItems, EpicCraftCustom, RozenDungeon. Ghi nhận tình trạng không đọc được metadata JAR và sự sai lệch thông số giữa config.yml với lore trang bị.

## 1. Vai Trò & Tóm Tắt
NguyetCung (NguyetCung-1.0.0.jar, kích thước 10.242 bytes) là một micro-plugin tùy biến rất nhẹ trên server Purpur 1.21.11, chỉ có 1 file cấu hình duy nhất là plugins/NguyetCung/config.yml (157 bytes). Dựa trên các khóa cấu hình thực tế, plugin này xử lý nội tại hồi phục 15.0% máu và buff Kháng Sát Thương cấp 2 trong 5 giây (hồi chiêu 12 giây) cho người chơi đạt cấp 60 và cảnh giới 7 trở lên, đồng thời chặn kích hoạt trong thế giới eventmap.

## 2. Dùng Cho Việc Gì Trong Gameplay
Cung cấp cơ chế nội tại phòng thủ và hồi phục trong giao tranh (hồi 15.0% máu kết hợp buff Kháng Sát Thương bậc 2 trong 5 giây, hồi chiêu 12 giây) cho người chơi cấp độ từ 60 và cảnh giới từ bậc 7 (Luyện Hư) trở lên, gắn liền với bộ trang bị Đạo Phẩm Nguyệt Cung Tiên Y, đồng thời khóa hiệu ứng tại thế giới sự kiện eventmap.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Trạng thái bật/tắt: enabled: true (plugin đang được bật trên server).
- Thế giới bị vô hiệu hóa: disabled-worlds: [eventmap] - tắt toàn bộ hiệu ứng của plugin trong thế giới eventmap.
- Yêu cầu cấp độ: minimum-level: 60 - người chơi cần đạt tối thiểu cấp độ 60.
- Yêu cầu cảnh giới: minimum-realm: 7 - người chơi cần đạt tối thiểu cảnh giới bậc 7 (theo plugins/TuTienCore/realms.yml, bậc 7 là Luyện Hư, yêu cầu tái sinh bậc 2, 85.000.000 Tu Vi và 200.000 Thực Lực).
- Tỷ lệ hồi máu: heal-percent: 15.0 - hồi 15.0% máu khi kích hoạt hiệu ứng.
- Mức hiệu ứng kháng sát thương: resistance-level: 2 - cấp hiệu ứng Kháng Sát Thương bậc 2 (Resistance II).
- Thời lượng hiệu ứng: duration-ticks: 100 - duy trì hiệu ứng trong 100 ticks (tương đương 5 giây).
- Thời gian hồi chiêu: cooldown-seconds: 12 - thời gian chờ giữa hai lần kích hoạt là 12 giây.

## 4. Lệnh & Quyền Chính
- Không trích xuất được danh sách lệnh và quyền hạn từ NguyetCung-1.0.0.jar do jar_descriptor gặp lỗi đọc header (unpack requires a buffer of 32 bytes) và file JAR không nằm trong snapshot cục bộ.
- Thư mục plugins/NguyetCung/ chỉ có duy nhất 1 file config.yml, không có file messages.yml hay thư mục menu/gui, cho thấy plugin nhiều khả năng hoạt động hoàn toàn tự động qua event listener khi giao chiến hoặc chỉ dùng lệnh nội bộ không cấu hình ngoài YAML.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm liên quan trong MMOItems (item-sets.yml và armor.yml): Set TT2026_NGUYET_CUNG mang tên Nguyệt Cung Tiên Y (tier DAOPHAM, required-level 60, tutien-realm-requirement 7, linh-can-requirement quang) gồm 4 món: NGUYET_CUNG_TIEN_Y_MU (NETHERITE_HELMET), NGUYET_CUNG_TIEN_Y_AO (NETHERITE_CHESTPLATE), NGUYET_CUNG_TIEN_Y_QUAN (NETHERITE_LEGGINGS), NGUYET_CUNG_TIEN_Y_GIAY (NETHERITE_BOOTS). Mỗi món cộng 16000.0 max-health, 40.0 max-mana, 5.0 critical-strike-power, 5.0 pvp-damage, 20.0 dan-duoc-forge-luck-bonus. Khi đủ 4 món trong MMOItems nhận thêm 35.0 damage-reduction, 30.0 max-health-percent, 25.0 skill-damage.
- Vật phẩm tiền cấp trong MMOItems: Bộ Nguyệt Quang (set NGUYET_QUANG, tier THANPHAM, required-level 40) gồm NGUYET_QUANG_MAO, NGUYET_QUANG_GIAP, NGUYET_QUANG_HO_TUI, NGUYET_QUANG_NGHE dùng làm phôi nâng cấp.
- Công thức chế tạo tại EpicCraftCustom (tỷ lệ thành công ChanceSuccess: 100.0): Mỗi món Nguyệt Cung Tiên Y cần 1 món Nguyệt Quang tương ứng cùng 200 BANHTRUNGTHU_HAPHAM, 99 BANHTRUNGTHU_TRUNGPHAM, 64 BANHTRUNGTHU_THUONGPHAM, 48 BANHTRUNGTHU_CUCPHAM, 32 BANHTRUNGTHU_TIENPHAM, 8 BANHTRUNGTHU_BAKHI, 8 TUIYNGUYETTICH100K (thuộc nhóm NGUYENLIEUEVENT).
- Menu, rương, quái, shop: Không có file cấu hình menu, rương, quái hay shop nào trong plugins/NguyetCung/.
- Thế giới áp dụng: Áp dụng trên các thế giới thông thường, tắt tại thế giới eventmap.

## 6. Liên Kết Hệ Sinh Thái Plugin
- TuTienCore: đối chiếu mốc minimum-realm: 7 với cảnh giới Luyện Hư trong plugins/TuTienCore/realms.yml. Đồng thời plugins/TuTienCore/trung-thu-passives.yml cũng có cấu hình armor.palace-cooldown-seconds: 18 (liên quan đến nội tại bộ giáp Nguyệt Cung).
- MMOItems và Nexo: khớp trực tiếp về chủ đề và điều kiện sử dụng với bộ giáp Nguyệt Cung Tiên Y (set TT2026_NGUYET_CUNG trong item-sets.yml và 4 món trong armor.yml), cùng yêu cầu required-level: 60, tutien-realm-requirement: 7 và dùng model Nexo eagle_ascendant.
- EpicCraftCustom: 4 công thức chế tạo bộ Nguyệt Cung Tiên Y trong plugins/EpicCraftCustom/craft/thudanggiap/ (nguyetcungtieny.yml, nguyetcungtienyao.yml, nguyetcungtienyquan.yml, nguyetcungtienygiay.yml) cho phép nâng cấp 100% thành công từ bộ Nguyệt Quang cùng nguyên liệu sự kiện Trung Thu.
- RozenDungeon: cấu hình disabled-worlds: [eventmap] khớp với thế giới eventmap nơi RozenDungeon đặt các spawner sự kiện (imported_mythic_spawners.yml và normal-spawner-state.yml), nhằm giữ cân bằng sức mạnh tại map sự kiện.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi trích xuất descriptor JAR: jar_descriptor của NguyetCung-1.0.0.jar trả về null toàn bộ kèm lỗi unpack requires a buffer of 32 bytes. Cần kiểm tra trực tiếp file JAR trên server thực tế để xác minh file có bị lỗi đóng gói, obfuscate hay thiếu plugin.yml/paper-plugin.yml hay không, và xác nhận plugin có đang nạp thành công trong console khi khởi động Purpur 1.21.11.
- Sai lệch thông số giữa config.yml và lore vật phẩm MMOItems: Lore trên 4 món NGUYET_CUNG_TIEN_Y_* trong MMOItems/item/armor.yml mô tả nội tại Nguyệt Cung Hộ Thể hồi 10% máu tối đa, giảm thêm 20% sát thương trong 3 giây, hồi chiêu 18 giây. Trong khi đó config.yml của NguyetCung lại đặt heal-percent: 15.0, resistance-level: 2 (giảm 40% sát thương vanilla), duration-ticks: 100 (5 giây) và cooldown-seconds: 12. Thông số thực thi đang mạnh hơn mô tả hiển thị cho người chơi.
- Nguy cơ trùng lặp/xung đột cơ chế với TuTienCore: File plugins/TuTienCore/trung-thu-passives.yml cũng có cấu hình armor.palace-cooldown-seconds: 18 (trùng khớp với hồi chiêu 18 giây ghi trên lore). Nếu cả TuTienCore và NguyetCung cùng lắng nghe sự kiện mặc đủ bộ giáp Nguyệt Cung khi bị tấn công, người chơi có thể kích hoạt song song cả hai nội tại. Cần kiểm tra bytecode để biết bên nào đang thực sự xử lý nội tại bộ giáp này.
- Rủi ro hardcode logic trong JAR: config.yml chỉ chứa 8 tham số số học và tên world, không hề có cấu hình tên set MMOItems (TT2026_NGUYET_CUNG), ID vật phẩm, điều kiện linh căn (Quang, Thời Không, Hỗn Độn) hay câu thông báo khi kích hoạt. Điều này cho thấy toàn bộ phần kiểm tra trang bị, linh căn và tin nhắn nhiều khả năng bị hardcode bên trong mã nguồn Java.
- Chưa thể đánh giá an toàn luồng và reload: Do không có bytecode JAR trong snapshot, chưa thể xác nhận plugin có hỗ trợ lệnh reload cấu hình, có kiểm tra quyền hạn hay tương thích Region Thread nếu nâng cấp lên Folia hay không.
