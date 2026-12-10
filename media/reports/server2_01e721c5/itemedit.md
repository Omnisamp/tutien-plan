# Kênh Báo Cáo Plugin: ItemEdit (server2_01e721c5)

- **Mã kênh (Unit ID)**: `itemedit`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `ItemEdit-3.7.8.jar`
- **Nhóm chức năng**: Tiện ích quản trị & chỉnh sửa vật phẩm (Admin Item Editor & Server Item Database)
- **Trạng thái**: Đang bật nhưng mới dùng ở mức thử nghiệm admin (chưa tích hợp sản xuất)

## 1. Vai Trò & Tóm Tắt
ItemEdit 3.7.8 là plugin công cụ chỉnh sửa vật phẩm và lưu kho item phía admin/người chơi. Trên server TuTien Skyblock này, plugin đang chạy ở trạng thái gần như cấu hình gốc, chủ yếu phục vụ admin thử nghiệm chỉnh sửa hoặc sao lưu nhanh vật phẩm từ TurtleIsland và MMOItems chứ chưa đưa vào vận hành gameplay cho người chơi.

## 2. Dùng Cho Việc Gì Trong Gameplay
ItemEdit trên server2_01e721c5 đóng vai trò công cụ hỗ trợ admin tạo, chỉnh sửa nhanh thuộc tính vật phẩm (tên màu, lore, enchant, attribute, custom model data, ẩn cờ) và lưu trữ bản sao vật phẩm trong ServerItem để phát hoặc thử nghiệm. Tuy nhiên, dữ liệu thực tế cho thấy plugin mới chỉ được dùng rải rác ở mức test thủ công của quản trị viên, chưa trở thành kho vật phẩm chính thức cho người chơi hay hệ thống thưởng tự động.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Phiên bản cấu hình config-version: 8, plugin ItemEdit 3.7.8 (tác giả Emanon), bật check-updates: true.
- Đa ngôn ngữ tự động: mặc định en, use_multilanguage: true, regen_files: true. Có sẵn cả languages/en.yml và languages/vi.yml nên client tiếng Việt tự nhận thông báo tiếng Việt.
- Bật itemedit.paper_hide_fix: true để xử lý lỗi ẩn thuộc tính mặc định vật phẩm trên Paper/Purpur từ 1.20.6 trở lên.
- Cấu hình serveritem: bật replace-holders: true (thay thế %player_name%, %player_uuid% và PlaceholderAPI khi give/take/buy/sell) và give-drops-excess: true (rơi vật phẩm dư ra đất khi túi đồ đầy).
- Lưu trữ dạng YAML (store-by-uuid: true, giới hạn player-item-limit: 45 vật phẩm mỗi người chơi; phần mongodb để cấu hình mẫu cục bộ chưa sử dụng).
- Ghi log ra cả console và file theo ngày (yyyy.MM.dd, định dạng giờ [dd.MM.yyyy HH:mm:ss]) cho 5 hành động của serveritem: give, giveall, take, sell, buy, cùng log khi văn bản bị chặn.
- Kiểm duyệt nội dung người chơi chỉnh sửa: chặn theo regex tiếng Anh mặc định (72 mẫu), từ cấm mẫu mặc định myblockedworldexample123, không chặn Material nào trong type-blocked-rename và type-blocked-lore, giới hạn 16 dòng lore và 120 ký tự cho tên/dòng lore.
- Giao diện GUI (gui.yml): cấu hình nút previous-page (ARROW), next-page (ARROW), back (BARRIER), page-info (NAME_TAG), playeritems 5 hàng và serveritems 5 hàng (trong khi cuối config.yml vẫn còn dòng gui.playeritems.rows: 6).
- Tệp loreCopy.yml chỉ chứa mẫu mặc định example_lore (3 dòng), chưa có mẫu lore sự kiện hay tu tiên thực tế. Tệp aliases.yml định nghĩa sẵn bảng alias đầy đủ cho Purpur 1.21.11 gồm enchant mới (density, breach, wind_burst, lunge) và ae_glow.

## 4. Lệnh & Quyền Chính
- Lệnh chính /itemedit (/ie) với 25 lệnh con đang bật trong commands.yml: rename, lore, hide, hideall, durability (damage), unbreakable, amount, skullowner, color, enchant, booktype, potioneffect, banner, fireworkpower, firework, eggtype (spawnereggtype), attribute, tropicalfish, repaircost, custommodeldata, axolotltype (axolotlvariant), listaliases, compass, goathornsound, help (8 lệnh mỗi trang).
- 15 lệnh con thuộc tính 1.20.5-1.21+ trong commands.yml đang để name: '' (chưa gán tên lệnh nên không gọi được qua lệnh): hidetooltip, equipment, food, maxstacksize, maxdurability, fireresistent, glider, glow, rarity, bookauthor, itemmodel, tooltipstyle, armortrim, bookenchant, type.
- Lệnh /serveritem (/si) với 13 lệnh con đang bật: give, giveall, drop, take, save, delete, update, show, setnick, sell, buy, sellmax, buymax. Có hỗ trợ log chi tiết khi phát hoặc mua bán vật phẩm.
- Lệnh /itemstorage (/is hoặc /itemstorage) với 5 lệnh con đang bật: save, update, delete, show, get. Lưu ý rủi ro xung đột alias /is với plugin SuperiorSkyblock2 nếu không phân quyền hoặc tắt alias.
- Nhóm quyền tham chiếu từ cấu hình: quyền bypass bộ lọc từ cấm, quyền itemedit.bypass.lore_line_limit (vượt giới hạn 16 dòng lore), itemedit.bypass.rename_length_limit (vượt giới hạn 120 ký tự tên), itemedit.bypass.lore_length_limit (vượt giới hạn 120 ký tự mỗi dòng lore). Trong snapshot không thấy file cấp quyền của người chơi cho ItemEdit.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Kho người chơi (database/player-database.yml): 0 bytes (trống hoàn toàn, chưa có người chơi nào sử dụng ItemStorage).
- Kho server (database/server-database.yml) hiện chỉ có 2 vật phẩm thử nghiệm:
- 1. ID 'test': vật phẩm amethyst_cluster (số lượng 1), tên hiển thị 'Tiên Phủ' (in đậm, màu vàng), lore 2 dòng ('Đặt trong tiên đảo để dựng Nhà Chính.', 'Nâng cấp để đổi ngoại hình và tăng buff tu vi.'), mang dữ liệu turtleisland:main_building_item: 1b. Đây là vật phẩm nhà chính của đảo được admin lưu tạm để test.
- 2. ID 'sadfasdfasfa': vật phẩm blaze_powder (max stack 99, unbreakable, tooltip_style minecraft:legendary, ẩn attribute/enchant/unbreakable), tên hiển thị gradient vàng 'Hoa Linh Nguyên', lore 5 sao Nguyên Liệu Event dùng font dịch chuyển <shift:12>, Phẩm Cấp Cực, mô tả dùng để chế tác vật phẩm cấp Cực. Đây là bản sao lưu từ MMOItems (ID HOA_LINH_NGUYEN_CUC, loại NGUYENLIEUEVENT, phẩm chất CUCPHAM, khóa craft/enchant/repair/smelt/smith/interact).
- Menu GUI: chỉ có 2 giao diện danh sách mặc định là playeritems (5 hàng trong gui.yml, 6 hàng trong config.yml) và serveritems (5 hàng), chưa tùy biến icon hay tiêu đề theo chủ đề Tu Tiên.

## 6. Liên Kết Hệ Sinh Thái Plugin
- PlaceholderAPI: được hỗ trợ thay thế placeholder trong tên và lore của vật phẩm lưu tại ServerItem (khi replace-holders: true).
- TurtleIsland: server-database.yml đang lưu vật phẩm test có gắn NBT/PublicBukkitValues của TurtleIsland (turtleisland:main_building_island và turtleisland:main_building_item).
- MMOItems: server-database.yml đang lưu vật phẩm sadfasdfasfa vốn là nguyên liệu tạo ra từ MMOItems (MMOITEMS_ITEM_ID: HOA_LINH_NGUYEN_CUC, MMOITEMS_ITEM_TYPE: NGUYENLIEUEVENT, MMOITEMS_TIER: CUCPHAM).
- Không tìm thấy cấu hình của plugin khác (DeluxeMenus, CrateReloaded, CrazyCrates, ExcellentCrates, ShopGUIPlus, Skript, TuTien*) gọi trực tiếp lệnh /ie, /si hay /serveritem trong các tệp YAML snapshot, cho thấy ItemEdit hiện chỉ dùng thủ công cho admin chứ chưa tích hợp vào luồng shop/crate tự động.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Rác thử nghiệm trong dữ liệu sản xuất: server-database.yml đang chứa 2 ID test là 'test' (vật phẩm Tiên Phủ có gắn UUID đảo cụ thể 9085d242-ab9f-304d-aa90-6832d2353ef7) và 'sadfasdfasfa' (tên ID gõ bừa cho Hoa Linh Nguyên). Nên xóa sạch trước khi mở server hoặc thay bằng quy ước đặt ID rõ ràng.
- Xung đột lệnh /is với SuperiorSkyblock2: nhóm lệnh itemstorage thường dùng alias /is. Trên server Skyblock dùng SuperiorSkyblock2, nếu không chặn hoặc ưu tiên lệnh thì người chơi gõ /is có nguy cơ xung đột hoặc nếu lỡ cấp quyền itemstorage sẽ gây nhầm lẫn nghiêm trọng.
- Thiếu bộ lọc từ cấm tiếng Việt: mục blocked.words chỉ còn từ mẫu 'myblockedworldexample123' và blocked.regex chỉ lọc từ tục tiếng Anh. Nếu có ý định cấp quyền /ie rename hoặc /ie lore cho người chơi (ví dụ VIP đổi tên vũ khí), bộ lọc hiện tại hoàn toàn không chặn được từ ngữ vi phạm tiếng Việt.
- Khóa cấu hình bị chồng chéo và bật chưa hết tính năng 1.21.11: cuối config.yml khai báo gui.playeritems.rows: 6 trong khi gui.yml khai báo playeritems.rows: 5. Đồng thời 15 lệnh chỉnh component hiện đại của Minecraft 1.21+ trong commands.yml (như itemmodel, tooltipstyle, rarity, food, equipment, armortrim, glow, maxstacksize) đang để rỗng name: '', hạn chế khả năng admin chỉnh các vật phẩm 1.21.11 trực tiếp bằng ItemEdit.
- Lỗi đọc descriptor JAR: quá trình quét JAR gặp lỗi 'unpack requires a buffer of 32 bytes' khi trích xuất jar_descriptor, nhưng plugin vẫn có đầy đủ dữ liệu cấu hình và version.yml ghi nhận phiên bản 3.7.8. Ngoài ra lưu ý giữ regen_files: true sẽ tự ghi đè file ngôn ngữ nếu thay đổi phiên bản game, dễ làm mất bản dịch tự chỉnh nếu sau này sửa vi.yml.
