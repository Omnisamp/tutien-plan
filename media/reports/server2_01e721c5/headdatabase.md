# Kênh Báo Cáo Plugin: HeadDatabase (server2_01e721c5)

- **Mã kênh (Unit ID)**: `headdatabase`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `HeadDatabase-4.23.0.jar`
- **Nhóm chức năng**: Trang trí, Giao diện và Thư viện Custom Head
- **Trạng thái**: Đã cài đặt với cấu hình gần như mặc định, thiếu dữ liệu plugin.yml từ file JAR do lỗi trích xuất unpack requires a buffer of 32 bytes

## 1. Vai Trò & Tóm Tắt
HeadDatabase phiên bản 4.23.0 là plugin quản lý và cung cấp kho custom head theo danh mục, hỗ trợ tìm kiếm, gắn nhãn sự kiện theo ngày, định giá mua bán đầu và tạo danh mục đầu tùy chỉnh. Trên server TuTien Skyblock, plugin hiện ở trạng thái cài đặt mặc định, chưa tùy biến cho ngữ cảnh Tu Tiên và chưa tích hợp sâu vào các menu hoặc hòm quà khác.

## 2. Dùng Cho Việc Gì Trong Gameplay
HeadDatabase đóng vai trò thư viện đầu người chơi và vật phẩm trang trí cho server TuTien Skyblock trên Purpur 1.21.11. Theo tài liệu thiết kế tại TuTienCore/gameplay.md, plugin được định hướng hỗ trợ hiển thị biểu tượng cho DeluxeMenus và cung cấp đầu trang trí cho người chơi xây dựng đảo SuperiorSkyblock2 hoặc phục vụ quản trị viên lấy icon cấu hình menu, sự kiện. Tuy nhiên, dữ liệu thực tế cho thấy plugin hiện vẫn giữ cấu hình mặc định tiếng Anh, chưa kích hoạt bán đầu bằng tiền tệ và chưa được liên kết trực tiếp vào các menu hay hòm quà đang chạy.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Ngôn ngữ và hiển thị: locale đang đặt en_US trong danh sách 20 file .lang tại thư mục texts, chưa Việt hóa sang tiếng Việt. Chế độ show-permission bật true, drop-overflow-heads-message tắt false.
- Kết nối kho dữ liệu đầu: attempt-amount đặt là 10 lần thử, poll-rate là 360 phút để kiểm tra cập nhật từ spigotmc.org mỗi 6 giờ.
- Hành vi đặc biệt: cooldown-heads tắt false với cooldown-time mặc định 3 giây, drop-overflow-heads tắt false để không làm rơi đầu ra đất khi túi đồ đầy, keep-category tắt false, use-chat-search tắt false nên tìm kiếm qua lệnh thay vì nhập chat, return-name-on-pickup bật true, experimental-loading bật true với loadHeadAmount là 9 và loadTimeDelay là 10.0, nhưng sẽ tự động vô hiệu trên phiên bản 1.13 trở lên.
- Lọc và chỉnh sửa cơ sở dữ liệu: bedrock-support tắt false, remove-invalid-heads tắt false, chặn nhóm đầu có thẻ TAG:Alcohol trong disabled-heads, đổi tên đầu ID 12105 thành Iron Armour Herobrine trong rename-heads.
- Quản lý danh mục: disabled-categories đang tắt chuỗi rỗng, online_players, custom2, custom3, custom4, custom5, chỉ giữ lại 10 danh mục mặc định và danh mục custom.
- Kinh tế mua bán đầu: Economy-Enabled đang là false. Các thông số mẫu đặt sẵn gồm Economy-Type là currency, Economy-Currency là ký tự đô la, Economy-Item là gold_ingot, Economy-CustomModelData là -1, close-inventory-on-failed-purchase và close-inventory-on-successful-purchase đều là false.

## 4. Lệnh & Quyền Chính
- Lệnh tìm kiếm đầu trong dữ liệu ngôn ngữ en_US.lang: /hdb search [input], dùng để tìm đầu theo từ khóa khi use-chat-search đang là false.
- Lệnh lấy đầu người chơi trong dữ liệu ngôn ngữ en_US.lang: /phead [name], cấu hình giá mẫu phead-price là 100 nhưng hiện Economy-Enabled đang tắt.
- Phản hồi thiếu quyền trong config.yml: show-permission được đặt là true, sẽ in ra tên permission node kèm thông báo messages.noPermission khi người chơi không đủ quyền.
- Giới hạn dữ liệu JAR: file HeadDatabase-4.23.0.jar dung lượng 161862 bytes bị lỗi unpack requires a buffer of 32 bytes khi trích xuất jar_descriptor, nên không đọc được bảng commands và permissions đầy đủ từ plugin.yml.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu chính và điều hướng: sử dụng các slot 10 đến 16, 19 đến 25, 28 đến 34 cho danh mục. Nút info dùng oak_sign ở slot 41, suggest dùng writeable_book ở slot 42, search dùng compass ở slot 43 đều đang bật. Nút command dùng barrier ở slot 49 gắn lệnh menu đang tắt false. Nền menu dùng light_gray_stained_glass_pane và viền dùng gray_stained_glass_pane, biểu tượng đang tải là player_head. Điều hướng arrow-menu-nav-enabled đang tắt false nên dùng kiểu phân trang giấy paper mặc định. Nếu bật điều hướng mũi tên, các slot là 45 cho book quay lại, 47 cho arrow lùi, 49 cho empty_map trang hiện tại, 51 cho arrow tới, 53 cho compass tìm kiếm.
- 16 danh mục cấu hình và ID biểu tượng: alphabet là 164, animals là 335, blocks là 106, decoration là 4151, food_drinks là 22, humans là 3996, humanoid là 1530, miscellaneous là 537, monsters là 4187, plants là 11461, custom đến custom5 dùng 242, online_players dùng 2669.
- Bảng giá mẫu khi bật Economy: blocks-price là 200, phead-price và 10 nhóm mặc định cùng online_players-price là 100, nhóm custom đến custom5 là 1000.
- Nhóm sự kiện featured-tags tại các slot 37 đến 43: gồm 18 dòng theo mùa và ngày lễ như event.halloween với ID 13779, 12750, 13584, 12581 từ 20-10 đến 7-11, event.christmas với ID 1594, 3158, 2910 từ 24-11 đến 31-12, event.newYear với ID 4446, 4447, 4448 từ 1-1 đến 7-1, event.valentines từ 1-2 đến 21-2, event.4thOfJuly từ 3-7 đến 5-7, event.easter từ 31-3 đến 30-4, event.winter hai đợt từ 25-10 đến 31-12 và 1-1 đến 31-3, event.summer từ 15-6 đến 30-9, event.MayThe4th từ 1-5 đến 8-5, event.piDay từ 13-3 đến 15-3, event.pokemon từ 26-2 đến 28-2, event.StPatricksDay từ 16-3 đến 18-3, event.dayOfTheDead từ 1-11 đến 3-11, event.pirate từ 18-9 đến 20-9, event.taco từ 3-10 đến 5-10, event.mario từ 9-3 đến 11-3, và messages.recentHeads từ 1-1 đến 31-12.
- Danh mục custom đang bật: chứa 6 đầu giới thiệu mặc định của tác giả gồm Head Database, Made by, Arcaniax, dấu gạch ngang, Hosted by, LordRazen. Các danh mục đã tắt gồm custom2 với player's head giá 100, Steve's skull giá 100, Skeleton skull giá 200, Wither skeleton skull giá 3000, Zombie head giá 200, Creeper head giá 200, Dragon head giá 10000, custom3 với head from ID 20360, custom4 và custom5 với đầu mẫu base64.

## 6. Liên Kết Hệ Sinh Thái Plugin
- TuTienCore: trong file plugins/TuTienCore/gameplay.md dòng 1367, HeadDatabase được liệt kê làm plugin hỗ trợ cho hệ thống Menu và GUI bên cạnh DeluxeMenus.
- DeluxeMenus, ExcellentCrates, LuckPerms: kiểm tra trực tiếp cấu hình hiện có trên server cho thấy chưa có menu, hòm quà hay nhóm quyền nào gọi trực tiếp ID đầu hdb hoặc từ khóa HeadDatabase.
- CrazyCrates: các file mẫu trong plugins/CrazyCrates/crates và examples chỉ chứa dòng chú thích mặc định của plugin nhắc tới HeadDatabase by Arcaniax, chưa sử dụng thực tế.
- Geyser-Spigot: server có cài Geyser-Spigot nhưng HeadDatabase đang để bedrock-support là false và trong thư mục Geyser-Spigot chưa có file custom-skulls.yml.
- Vault và PlayerPoints: server có cài cả hai plugin kinh tế này, nhưng do Economy-Enabled của HeadDatabase đang tắt nên chưa kết nối thu phí mua đầu.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Xung đột slot menu chính trong config.yml: main-menu-featured-tags-slots dùng các slot 37, 38, 39, 40, 41, 42, 43 đang trùng đè lên main-menu-info-slot là 41, main-menu-suggest-slot là 42 và main-menu-search-slot là 43 khi cả featured-tags-enabled và các nút chức năng đều bật true. Cần dời slot hoặc tắt bớt nút thừa để tránh ghi đè item trong GUI.
- Lỗi đọc metadata file JAR: HeadDatabase-4.23.0.jar gặp lỗi unpack requires a buffer of 32 bytes khi đọc jar_descriptor, cần kiểm tra lại tính toàn vẹn của file JAR trên máy chủ thật để bảo đảm plugin khởi chạy bình thường trên Purpur 1.21.11.
- Thiếu khóa ngôn ngữ sự kiện: config.yml khai báo event.StPatricksDay và event.dayOfTheDead trong featured-tags nhưng hai khóa này không có mặt trong file texts/en_US.lang, dễ hiển thị tên khóa thô khi tới ngày sự kiện.
- Rủi ro kinh tế và quyền hạn: Economy-Enabled đang tắt false và cooldown-heads cũng tắt false. Nếu cấp quyền mở kho đầu cho người chơi thường mà không bật Economy hoặc kiểm soát danh mục custom2 vốn có các đầu vanilla giá trị cao như Wither skeleton skull hay Dragon head thì có thể ảnh hưởng cân bằng sinh tồn Skyblock, dù hiện custom2 đã được tắt.
- Chưa đồng bộ bản địa hóa và Bedrock: toàn bộ thông báo đang dùng tiếng Anh trong en_US.lang, còn bedrock-support đang tắt false khiến người chơi qua Geyser-Spigot có thể không thấy đúng texture custom head khi mở giao diện hoặc đặt đầu trang trí.
- Còn thông tin mặc định của tác giả: nhóm custom vẫn đang bật và hiển thị 6 đầu tên Arcaniax, LordRazen, Made by, Hosted by, chưa được ẩn vào disabled-categories hoặc thay bằng đầu mang chủ đề server TuTien.
