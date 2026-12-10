# Kênh Báo Cáo Plugin: ItemEdit (server1_7943d656)

- **Mã kênh (Unit ID)**: `itemedit`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `ItemEdit-3.7.8.jar`
- **Nhóm chức năng**: Tiện ích chỉnh sửa vật phẩm và lưu trữ ServerItem (Item Utility / Admin Tool)
- **Trạng thái**: Đã cài đặt (ItemEdit-3.7.8.jar), cấu hình chủ yếu giữ nguyên mặc định của nhà phát hành, dữ liệu vật phẩm trống hoàn toàn (0 bytes), chưa vận hành trong gameplay chính.

## 1. Vai Trò & Tóm Tắt
ItemEdit v3.7.8 là plugin tiện ích chỉnh sửa thuộc tính vật phẩm (/ie), lưu trữ vật phẩm máy chủ (/si) và kho vật phẩm cá nhân (/is). Trên server1_7943d656 (Purpur 1.21.11 Tu Tiên / MMORPG), plugin đang chạy ở trạng thái gần như mặc định, chưa có dữ liệu vật phẩm nào được lưu và chưa được tích hợp vào các plugin gameplay khác.

## 2. Dùng Cho Việc Gì Trong Gameplay
Về mặt lý thuyết, ItemEdit phục vụ 3 nhóm mục đích trong gameplay server Tu Tiên / MMORPG: (1) Công cụ cho Admin và Builder tạo nhanh vật phẩm tùy biến (đổi tên màu hex, viết lore, gán CustomModelData cho resource pack, thêm enchant, chỉnh attribute, ẩn flag) hoặc cho người chơi VIP sử dụng lệnh đổi tên/lore vật phẩm có giới hạn kiểm duyệt; (2) Kho lưu trữ ServerItem (/si) để lưu và phát/bán vật phẩm mẫu cho người chơi qua lệnh console; (3) Kho lưu trữ cá nhân ItemStorage (/is) tối đa 45 món mỗi người chơi. Tuy nhiên, theo dữ liệu thực tế trên server1_7943d656, cả server-database.yml và player-database.yml đều rỗng 0 byte và không có plugin nào khác tích hợp, cho thấy ItemEdit hiện chỉ đóng vai trò công cụ admin thủ công/dự phòng, chưa tham gia vào vòng lặp gameplay chính (trang bị, linh thạch, đan dược, rương quà đã do MMOItems, Nexo, TuTienCore, TuTienForge và HexoCrates đảm nhận).

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Phiên bản ItemEdit-3.7.8.jar (xác nhận qua version.yml: previous_version: 3.7.8), config-version: 8, bật check-updates: true.
- Ngôn ngữ: default là en, bật use_multilanguage: true và regen_files: true; hiện có 2 file ngôn ngữ là languages/en.yml (43,217 bytes) và languages/vi.yml (50,882 bytes).
- Chỉnh sửa thuộc tính vật phẩm: bật paper_hide_fix: true trong config.yml để xử lý lỗi ẩn thuộc tính mặc định trên Paper/Purpur từ 1.20.6+.
- Kho ServerItem và Placeholder: bật serveritem.replace-holders: true (hỗ trợ %player_name%, %player_uuid% và PlaceholderAPI cho give/giveall/take/sell/sellmax/buy/buymax) và give-drops-excess: true (rơi đồ dư ra đất nếu túi đầy).
- Lưu trữ dữ liệu: storage.type: YAML, store-by-uuid: true, giới hạn player-item-limit: 45 vật phẩm mỗi người chơi; khối mongodb để mặc định (mongodb://127.0.0.1:27017, database itemedit) nhưng chưa sử dụng.
- Ghi log: bật log ra cả console và file (format yyyy.MM.dd, prefix [dd.MM.yyyy HH:mm:ss]) cho cả 5 hành động serveritem (give, giveall, take, sell, buy) và hành động chặn từ cấm.
- Bộ lọc kiểm duyệt văn bản khi sửa tên/lore: blocked.words chỉ còn giá trị mẫu mặc định myblockedworldexample123, blocked.regex gồm danh sách regex lọc từ thô tục tiếng Anh mặc định; type-blocked-rename và type-blocked-lore đang để rỗng ([]).
- Giới hạn chỉnh sửa cho người chơi: tối đa 16 dòng lore (lore-line-limit: 16), tối đa 120 ký tự cho tên vật phẩm (rename-length-limit: 120) và 120 ký tự cho mỗi dòng lore (lore-length-limit: 120), tính cả mã màu.

## 4. Lệnh & Quyền Chính
- Nhóm lệnh /itemedit (/ie) đang bật 26 lệnh con trong commands.yml: rename, lore, hide, hideall, durability (damage), unbreakable, amount, skullowner, color, enchant, booktype, potioneffect, banner, fireworkpower, firework, eggtype (spawnereggtype), attribute, tropicalfish, repaircost, custommodeldata, axolotltype (axolotlvariant), listaliases, compass, goathornsound, help (8 lệnh/trang).
- Nhóm lệnh /itemedit (/ie) đang bị để trống name: '' (chưa gán tên lệnh / vô hiệu hóa) cho 15 lệnh con mới: hidetooltip, equipment, food, maxstacksize, maxdurability, fireresistent, glider, glow, rarity, bookauthor, itemmodel, tooltipstyle, armortrim, bookenchant, type.
- Nhóm lệnh /serveritem (/si) bật đủ 13 lệnh con: give, giveall, drop, take, save, delete, update, show, setnick, sell, buy, sellmax, buymax.
- Nhóm lệnh /itemstorage (/is) bật đủ 5 lệnh con: save, update, delete, show, get.
- Lệnh quản trị bổ sung ghi nhận trong file ngôn ngữ (en.yml, vi.yml): /itemeditreload (tải lại cấu hình) và /itemeditimport ItemEditor (nhập vật phẩm từ plugin ItemEditor cũ).
- Quyền hạn (permissions) từ file JAR không đọc được trực tiếp do lỗi giải nén descriptor (unpack requires a buffer of 32 bytes); tuy nhiên theo config.yml và en.yml, plugin sử dụng các nhóm quyền như itemedit.bypass.lore_line_limit, itemedit.bypass.rename_length_limit, itemedit.bypass.lore_length_limit và kiểm tra quyền theo từng lệnh con (%permission%).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm đã lưu trong database/server-database.yml: 0 vật phẩm (file rỗng 0 bytes).
- Vật phẩm đã lưu trong database/player-database.yml: 0 vật phẩm (file rỗng 0 bytes).
- Mẫu lore trong loreCopy.yml: chỉ có 1 nhóm mẫu mặc định tên example_lore với 3 dòng tiếng Anh ví dụ (&fThis is a configuration example...), chưa có mẫu lore Tu Tiên nào.
- Rương quay / tỷ lệ / shop / quái / thế giới: không có cấu hình rương, tỷ lệ rơi, quái vật hay thế giới riêng trong ItemEdit; các lệnh mua/bán chỉ là cấu trúc mặc định của ServerItem (/si sell, buy, sellmax, buymax) và chưa có mặt hàng nào.
- Menu GUI trong gui.yml và languages/vi.yml: giao diện playeritems (5 hàng - 45 ô, nút page-info dùng NAME_TAG), giao diện serveritems (5 hàng - 45 ô, nút page-info dùng NAME_TAG), các nút điều hướng previous-page (ARROW), next-page (ARROW), back (BARRIER), cùng 3 GUI phụ trợ là Trình Chọn Màu (colorselector), Trình Chỉnh Sửa Biểu Ngữ (banner) và Trình Chỉnh Sửa Pháo Hoa (firework).

## 6. Liên Kết Hệ Sinh Thái Plugin
- Hỗ trợ PlaceholderAPI thông qua serveritem.replace-holders: true trong config.yml để thay thế placeholder trong tên và lore vật phẩm khi cấp phát hoặc mua bán.
- Hỗ trợ Vault (và plugin kinh tế tương thích) ngầm định thông qua các lệnh giao dịch /serveritem sell, sellmax, buy, buymax, tuy nhiên chưa được cấu hình sử dụng thực tế.
- Trong aliases.yml có ghi nhận 24 nhóm alias tham số hệ thống (2,455 dòng) tự động quét từ môi trường Purpur 1.21.11, bao gồm cả enchant mới như lunge (1.21.11) và enchant không phải vanilla như glowing_enchant, ae_glow, cùng một số dòng chú thích liên kết ItemTag (custom_flags).
- Kiểm tra chéo toàn bộ thư mục plugins/ của server1_7943d656 (gồm MMOItems, Nexo, HexoCrates, TuTienCore, TuTienForge, zMenu, Skript, Essentials, LuckPerms, LeDatTheForge) không phát hiện bất kỳ menu, script hay plugin nào gọi lệnh /itemedit, /ie, /serveritem, /si hay /itemstorage.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- 15 lệnh con quan trọng cho Minecraft 1.20.5 - 1.21.11 bị vô hiệu hóa trong commands.yml (để name: ''), bao gồm: itemmodel, tooltipstyle, equipment, food, maxstacksize, maxdurability, fireresistent, glider, glow, rarity, hidetooltip, armortrim, bookenchant, bookauthor, type. Đây là dấu hiệu commands.yml được giữ từ phiên bản cũ và chưa cập nhật tên lệnh khi lên bản 3.7.8 trên Purpur 1.21.11, khiến Admin mất khả năng chỉnh các Data Component mới của 1.21.x qua /ie.
- Xung đột cấu hình GUI giữa config.yml và gui.yml: config.yml dòng 193-195 khai báo gui.playeritems.rows: 6 trong khi gui.yml dòng 15 khai báo playeritems.rows: 5, đồng thời cuối gui.yml lại có thêm nhánh trùng lặp gui.playeritems.page-info. Cần dọn dẹp để tránh nhầm lẫn kích thước menu.
- Khoảng trống ngôn ngữ và nội dung kiểm duyệt: config.yml vẫn đặt language.default: en (chỉ chuyển sang vi.yml nếu client người chơi cài tiếng Việt); danh sách blocked.words chỉ có chuỗi ví dụ myblockedworldexample123 và blocked.regex chỉ chặn từ thô tục tiếng Anh, hoàn toàn không chặn từ cấm tiếng Việt nếu cho phép người chơi dùng /ie rename hoặc /ie lore.
- Rủi ro lệ thuộc PlaceholderAPI trong serveritem.replace-holders: true: như chính chú thích của config.yml cảnh báo, nếu lưu vật phẩm có placeholder %player_name% rồi người chơi đổi tên hoặc giao dịch cho người khác, các lệnh kiểm tra/thu hồi/bán (/si take, /si buy) sẽ không khớp và thất bại.
- Rủi ro hiệu năng và bảo mật nếu cấp quyền cho người chơi: hiện plugin đang bật check-updates: true và regen_files: true (có thể tự động ghi đè file ngôn ngữ nếu đổi phiên bản server); đồng thời nếu cấp nhầm quyền /ie attribute, /ie enchant, /ie maxstacksize hoặc /si cho người chơi thường mà không tách quyền chặt chẽ trong LuckPerms, người chơi có thể tạo vật phẩm chỉ số vô hạn. Cần xác minh lại bộ quyền LuckPerms (không đọc được từ snapshot vì LuckPerms chỉ có config.yml và không có file export YAML người dùng).
- Lỗi trích xuất metadata file JAR: công cụ đọc descriptor của ItemEdit-3.7.8.jar gặp lỗi 'unpack requires a buffer of 32 bytes', tuy nhiên toàn bộ 10 file cấu hình trong plugins/ItemEdit đều đã được tải đầy đủ và kiểm chứng trực tiếp.
