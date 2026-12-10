# Kênh Báo Cáo Plugin: PlaceholderAPI (server2_01e721c5)

- **Mã kênh (Unit ID)**: `placeholderapi`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `PlaceholderAPI-2.12.2.jar`
- **Nhóm chức năng**: Core Placeholder & Cross-Plugin Integration
- **Trạng thái**: Đã cài đặt phiên bản 2.12.2 với cấu hình hoạt động hoàn chỉnh cho 10 expansion, được sử dụng rộng rãi bởi hơn 20 plugin khác nhau trên server, nhưng metadata trong JAR và 13 file expansion JAR chưa được trích xuất đầy đủ trong snapshot.

## 1. Vai Trò & Tóm Tắt
PlaceholderAPI phiên bản 2.12.2 là plugin hạ tầng cốt lõi trên server2_01e721c5, đảm nhiệm việc cung cấp và chuyển đổi placeholder giữa các plugin hệ thống, gameplay Tu Tiên, Skyblock, Phụ bản và Giao diện người chơi. Trong thư mục plugin trên server có 14 tệp với tổng dung lượng 491674 bytes, bao gồm 1 tệp config.yml và 13 tệp jar mở rộng.

## 2. Dùng Cho Việc Gì Trong Gameplay
PlaceholderAPI đóng vai trò lớp trung gian dịch biến động cho toàn bộ server TuTien Skyblock, giúp đồng bộ dữ liệu giữa hệ thống Tu Tiên, Kinh tế Vault, Phụ bản RozenDungeon, Quái MythicMobs, Menu DeluxeMenus, Bảng điểm TAB, Hologram và Giao diện hỗ trợ Bedrock qua Floodgate. Nhờ 10 nhóm expansion được cấu hình, server không chỉ hiển thị thông tin người chơi, tiền tệ, ping và thời gian thực theo múi giờ Việt Nam mà còn xử lý logic game như kiểm tra và trừ vé sự kiện, hòm quà trong menu, tính toán tọa độ kỹ năng quái vật và vẽ thanh tiến độ đánh quái trong phụ bản.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Cấu hình chung trong plugins/PlaceholderAPI/config.yml xác nhận phiên bản 2.12.2 của tác giả extended_clip, bật check_updates: true, cloud_enabled: true với cloud_sorting: name, bật detect_malicious_expansions: true, tắt use_adventure_provided_replacer: false và debug: false.
- Định dạng boolean mặc định chuyển true thành yes và false thành no, date_format chung là MM/dd/yy HH:mm:ss.
- Expansion player: cấu hình ngưỡng ping medium 50 với màu vàng và high 100 với màu đỏ, low dùng màu xanh lá, cùng bảng ký hiệu 8 hướng la bàn N, S, E, W, NW, NE, SW, SE.
- Expansion server: giữ server_name mặc định là A Minecraft Server, múi giờ server.time.zone đặt là Asia/Ho_Chi_Minh theo locale en-US với hậu tố w, d, h, m, s, và màu TPS high xanh lá, medium vàng, low đỏ.
- Expansion localtime: định dạng ngày giờ riêng là dd/MM/yyyy hh:mma.
- Expansion checkitem: đang bật cả hai quyền thao tác vật phẩm là give_enabled: true và remove_enabled: true.
- Expansion vault: cấu hình rút gọn tiền tệ theo hệ số k cho nghìn, M cho triệu, B cho tỷ, T cho nghìn tỷ, Q cho triệu tỷ.
- Expansion progress: cấu hình thanh tiến độ dài 10 ký tự ô vuông, giá trị tối đa 100, làm tròn 2 chữ số thập phân, chữ completed xanh lá, in_progress vàng, remaining xám, trạng thái đầy là Completed, và replace_placeholder loại bỏ dấu phẩy thành dấu chấm.
- Expansion formatter: cấu hình rút gọn số từ thousands K đến decillions Dc theo pattern ###.# và rounding_mode half-up, định dạng số #,###,###.## theo locale en-US, định dạng thời gian theo d, h, m, s, ms, và rounding precision 0.
- Expansion string: ký tự phân tách separator là dấu gạch dưới, có bảng replacements.small-numbers chuyển các chữ số 0 đến 9 thành chữ số chỉ số dưới.
- Expansion math: bật cảnh báo Disable-Warnings: false, làm tròn half-up với Decimals: 3 và Debug: false.
- Expansion floodgate: ánh xạ tên thiết bị Bedrock và Java như Java, Bedrock, IOS, GOOGLE, WIN32, UWP, OSX, PS4, XBOX, NX, AMAZON, DEDICATED, GEARVR, HOLOLENS, UNKNOWN, cùng placeholder is-bedrock, xbox-xuid, xbox-username, locale, version.

## 4. Lệnh & Quyền Chính
- Lệnh quản trị mặc định của plugin được ghi chú trong config.yml là /papi ecloud để tải các expansion từ kho cloud.
- Thông tin descriptor trong file PlaceholderAPI-2.12.2.jar bị lỗi đọc metadata nên danh sách lệnh và quyền chi tiết từ plugin.yml không được trích xuất trong snapshot này.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu ticketBossEvent.yml: dùng checkitem_amount kiểm tra giấy PAPER có lore chứa Khu Boss Event, số lượng 1.
- Menu homEventFree.yml: dùng checkitem_amount_remove kiểm tra và xóa 1 light_blue_shulker_box có lore chứa #HOMMAYMAN.
- Menu homEventVip.yml: dùng checkitem_amount_remove kiểm tra và xóa 1 PURPLE_SHULKER_BOX có lore chứa #HOMCHITON.
- Menu homEvent.yml và thienDeBau.yml: dùng checkitem_amount_remove kiểm tra và xóa 1 COPPER_NAUTILUS_ARMOR có lore chứa #THIENDEBAU.
- Menu daoToDeBinh.yml: dùng checkitem_amount_remove kiểm tra và xóa 1 GOLDEN_NAUTILUS_ARMOR có lore chứa DAO TO QUY KHU.
- Menu info_menu.yml: dùng formatter_number_format hiển thị tutienlevel_attribute_points, vault_eco_balance cho Linh Thạch và playerpoints_points cho Cổ Thạch.
- Hologram FancyHolograms: dùng progress_bar kết hợp placeholder rozendungeon_kills và rozendungeon_required cho các tầng 1, 2, 3, 4, 5 và bicanh6.
- Quái MythicMobs: định dạng HP trên thanh tên các mob như void_hydra-mob.yml, mob_dungeon_tang4.yml và mob_dungeon_tang5.yml bằng formatter_number_format_vi-VN.

## 6. Liên Kết Hệ Sinh Thái Plugin
- DeluxeMenus: sử dụng checkitem trong các menu homEventFree.yml, homEventVip.yml, homEvent.yml, thienDeBau.yml, daoToDeBinh.yml, ticketBossEvent.yml để kiểm tra và thu hồi vật phẩm sự kiện, đồng thời dùng formatter trong info_menu.yml để hiển thị điểm thuộc tính, Linh Thạch từ Vault và Cổ Thạch từ PlayerPoints.
- MythicMobs: sử dụng formatter để định dạng máu HP theo locale vi-VN trong tên boss và quái như Void Hydra, Hắc Băng, Tuyết Sơn Hùng Bá, Huyết Pháp Sư, Huyết Tộc Công Tước, Kiếm Ma Huyết Tộc, và dùng math kết hợp string trong skill mob-facing_check-skills.yml để tách tọa độ x và z.
- FancyHolograms và TurtleIsland: sử dụng progress để vẽ thanh tiến độ giết quái trong RozenDungeon bằng bộ font tùy biến ttgui:progress và thanh tiến độ đảo trong main-building.yml.
- TAB, InteractiveChat, CaptureFarm, TuTienCore, UnlimitedNameTags, MMOPower: sử dụng nhóm placeholder vault và player để hiển thị số dư Linh Thạch, prefix, phần trăm thưởng tài chính và thông tin người chơi trên bảng điểm, chat và thẻ tên.
- MMOCore, MMOItems, RozenDungeon, FancyNpcs, EconomyShopGUI, ExcellentCrates, TurtleQuest, TurtleTutorial, TurtleGiftCode, LeDatSignLink, ItemEdit, nightcore: sử dụng placeholder nhóm player như tên, cấp độ, displayname và thế giới trong điều kiện mở phụ bản, quest, lệnh thưởng và giao diện.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Rủi ro bảo mật từ checkitem: cấu hình đang bật checkitem.give_enabled: true và remove_enabled: true. Việc cho phép tạo vật phẩm thông qua placeholder rất nguy hiểm nếu có bất kỳ plugin chat, đổi tên vật phẩm, biển hiệu hoặc sách nào cho phép người chơi nhập chuỗi và được parse qua PlaceholderAPI, vì kẻ gian có thể tự tạo item hoặc gây dupe. Nên tắt give_enabled về false nếu không có menu nào dùng tính năng phát item qua checkitem.
- Hiệu năng Adventure component trên Purpur 1.21.11: use_adventure_provided_replacer đang tắt false. Khi có nhiều plugin dùng MiniMessage như FancyHolograms, MythicMobs và CaptureFarm gọi placeholder liên tục, cần theo dõi CPU và có thể thử nghiệm bật true nếu phát hiện giật lag hoặc lỗi hiển thị màu sắc.
- Tải CPU do lồng placeholder và tính toán biểu thức trong MythicMobs: việc dùng math, string trong skill mob-facing_check-skills.yml và formatter trên thanh tên HP của boss cập nhật liên tục có thể tăng chi phí parse nếu có nhiều quái cùng hoạt động.
- Giá trị mặc định chưa đồng bộ hoàn toàn: server.server_name vẫn để là A Minecraft Server và progress.full để là Completed, trong khi server.time.zone đã được đổi sang Asia/Ho_Chi_Minh.
- Khoảng trống dữ liệu kiểm toán: trình trích xuất báo lỗi unpack requires a buffer of 32 bytes khi đọc PlaceholderAPI-2.12.2.jar và 13 file jar expansion bị bỏ qua khi đóng gói snapshot, do đó chưa kiểm tra được chính xác phiên bản từng expansion JAR hay các expansion tùy chỉnh ngoài 10 mục có trong config.yml.
