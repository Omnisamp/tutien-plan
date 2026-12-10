# Kênh Báo Cáo Plugin: LeDatNetwork-Backend (server1_7943d656)

- **Mã kênh (Unit ID)**: `ledatnetwork-backend`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `LeDatNetwork-Backend-1.0.0.jar`
- **Nhóm chức năng**: Hạ tầng mạng lưới, giám sát hệ thống và mạng xã hội liên máy chủ
- **Trạng thái**: Đang bật trên server Tu Tiên với bộ tính năng xã hội, hồ sơ cá nhân, gợi ý kết bạn, chuỗi bạn bè và thu thập chỉ số hoạt động, trong khi các module phân tích nâng cao và bảo vệ tài khoản admin đang tắt.

## 1. Vai Trò & Tóm Tắt
Plugin cầu nối backend trung tâm của hệ sinh thái LeDatNetwork trên server Tu Tiên chạy Purpur 1.21.11, phụ trách thu thập chỉ số vận hành về Proxy và MySQL, đồng thời cung cấp toàn bộ tính năng mạng xã hội liên máy chủ như bạn bè, theo dõi, hồ sơ cá nhân, gợi ý kết nối và chuỗi bạn bè nhận thưởng.

## 2. Dùng Cho Việc Gì Trong Gameplay
Đóng vai trò là cầu nối hạ tầng của cụm máy chủ Tu Tiên tới mạng lưới proxy chung, vừa thu thập dữ liệu vận hành cho bảng điều khiển quản trị và website, vừa cung cấp toàn bộ hệ thống cộng đồng liên máy chủ cho người chơi. Trong gameplay, người chơi sử dụng plugin này để kết nối bạn bè theo cơ chế theo dõi 1 chiều hoặc kết bạn 2 chiều, xem hồ sơ cá nhân kèm số dư Shards, nhận gợi ý kết bạn, dịch chuyển nhanh sang máy chủ nơi bạn bè đang chơi, và cày chuỗi đăng nhập cùng nhau mỗi ngày đủ 10 phút tại cùng một máy chủ để nhận tiền tệ và chìa khóa rương hiếm. Không có quái vật, thế giới tu tiên, kỹ năng chiến đấu hay cửa hàng mua bán vật phẩm nào được cấu hình trong plugin này.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Định danh máy chủ trong mạng: server.id là tutien, display-name là Tu Tiên, group là MAIN, kết nối tới proxy-id là proxy-1.
- Kết nối cơ sở dữ liệu MySQL dùng chung s49_networkamd qua cổng 3306, pool-size 2, worker-threads 2, queue-size 20000, ssl đang tắt. Thông tin mật khẩu và khóa bí mật được ẩn hoàn toàn.
- Truyền thông điệp liên máy chủ với Proxy qua 2 kênh ledatnetwork:main và ledatnetwork:metrics, protocol-version 1, timeout 3000ms, hàng đợi 2000 gói tin.
- Theo dõi và giám sát hiệu năng server: lấy mẫu mỗi 60 giây và đẩy dữ liệu mỗi 60 giây, ưu tiên plugin messaging có dự phòng ghi trực tiếp DB, lưu lịch sử tracking 30 ngày, mẫu web monitor 72 giờ, thông báo 7 ngày, cảnh báo máy chủ treo sau 180 giây.
- Theo dõi lệnh người chơi: bật chế độ ROOT_AND_SUBCOMMAND với độ sâu tối đa 2 và giới hạn 300 khóa duy nhất. Bỏ qua các lệnh xác thực gồm login, register, reg, l. Đánh dấu nhóm lệnh nhạy cảm gồm msg, tell, w, r, mail, changepassword.
- Mạng xã hội và theo dõi liên máy chủ đang bật ở bậc SECONDARY: quyền riêng tư mặc định FOLLOWERS, cooldown theo dõi 5 giây, giới hạn theo dõi tối đa 500 người, cache danh sách 2500ms tối đa 5000 mục. Có thông báo khi được theo dõi kèm nút bấm theo dõi lại và thông báo khi trở thành bạn bè 2 chiều, đang tắt thông báo khi bạn vào, thoát hoặc đổi máy chủ.
- Hồ sơ cá nhân đang bật: cho phép đặt bio và status tối đa 80 ký tự, tự động xóa thẻ MiniMessage, cache 60 giây, hiển thị trạng thái online, server hiện tại, lần đầu tham gia, server yêu thích, tổng thời gian chơi, số follower, following, friends và số dư Shards.
- Gợi ý kết bạn đang bật: tối đa 10 gợi ý, cache 600 giây, chấm điểm dựa trên bạn chung, máy chủ yêu thích và trạng thái online, hỗ trợ ẩn tạm thời theo giờ hoặc ẩn vĩnh viễn. Tính năng gửi tin nhắn gợi ý ngẫu nhiên định kỳ 6 đến 24 giờ đang tắt.
- Chuỗi bạn bè Friend Streak đang bật theo múi giờ Asia/Ho_Chi_Minh: hai người bạn cần online cùng nhau tối thiểu 10 phút trong ngày tại cùng máy chủ để tính chuỗi, cho phép trễ 1 ngày grace-days, hiển thị BossBar màu vàng trong 10 giây khi đạt chuỗi ngày. Có bảng mốc thưởng tại ngày 10, 30, 60, 90, 120, 150, 200.
- Các module đang tắt trong config.yml: plugin-snapshot, network-health, command-trend, growth-analytics, admin-security, friend-online-digest, friend-join-message, analytics.legacy-jobs.

## 4. Lệnh & Quyền Chính
- Lưu ý kỹ thuật: tệp JAR LeDatNetwork-Backend-1.0.0.jar gặp lỗi đọc descriptor khi giải nén nên không trích xuất được danh sách lệnh và permission từ plugin.yml hoặc paper-plugin.yml. Các lệnh dưới đây được xác nhận từ messages.yml và config.yml.
- Lệnh người chơi cho hệ thống bạn bè và theo dõi: /friends, /friends suggest, /friends suggest snooze <player> [giờ], /friends suggest dismiss <player>, /friends followers, /friends following, /friends filter <follower|following|friend>, /friends block <player>, /friends unblock <player>, /friends gui, /friends page <filter> <page>, /follow <player>, /unfollow <player>.
- Lệnh hồ sơ cá nhân: /bio <nội dung> và /status <nội dung|clear>, giới hạn tối đa 80 ký tự và lọc bỏ thẻ MiniMessage.
- Lệnh quản trị mạng lưới: /ledatnetwork reload, /ledatnetwork status, /ledatnetwork tracking report [server], /ledatnetwork tracking network, /ledatnetwork tracking top <playtime|commands> [server|global] [limit], /ledatnetwork monitor servers|series, /ledatnetwork monitor health, /ledatnetwork trend commands [server], /ledatnetwork growth overview, /ledatnetwork db|queues|cache, /ledatnetwork social lookup <player>, /ledatnetwork profile lookup <player>, /ledatnetwork audit <player>.
- Lệnh phía Proxy được nhắc trong cấu hình bảo mật: lnv security admin add <player> <discord id>.
- Phân quyền suy luận theo chức năng: không có tên node permission cụ thể trong cấu hình YAML, nhưng nhóm lệnh /ledatnetwork thuộc quyền quản trị, còn thông điệp admin-security bảo vệ các nhóm LuckPerms gồm owner, admin, staff và tài khoản có OP.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Phần thưởng mốc chuỗi bạn bè Friend Streak: mốc 10 ngày tặng mỗi người 3000 tiền qua lệnh eco give {player_a} 3000 và eco give {player_b} 3000. Mốc 30 ngày tặng mỗi người 1 chìa khóa rương rare qua lệnh crate key give {player_a} rare 1 và crate key give {player_b} rare 1. Các mốc 60, 90, 120, 150, 200 ngày đã khai báo danh sách nhưng phần thưởng đang để trống.
- Giao diện Native Dialog cho client 1.21.6 trở lên với min-protocol 772, bố cục 2 cột, tối đa 18 nút thao tác, tự động quay về Chest GUI cho client cũ hoặc không xác định: gồm 4 luồng dialog là friend, suggestion, profile và privacy.
- Chest GUI hiện đại trong social-ui.yml ở chế độ mode MODERN gồm 4 menu dạng ma trận: menu friends 45 ô với các nút PLAYER_HEAD cho summary và danh sách người chơi, HOPPER để đổi bộ lọc, OAK_SIGN để thêm kết nối, ARROW chuyển trang, NAME_TAG mở gợi ý, BARRIER đóng, COMPARATOR mở quyền riêng tư. Menu card 27 ô gồm PLAYER_HEAD thẻ bạn bè, COMPASS Vào cùng server hoặc GRAY_DYE khi bị khóa, BLAZE_POWDER Chuỗi bạn bè hoặc GRAY_DYE khi bị ẩn, NAME_TAG quản lý kết nối, ARROW quay lại, BARRIER đóng. Menu settings 27 ô chia 3 nhóm cài đặt riêng tư kèm ARROW và BARRIER. Menu choices 27 ô dùng PAPER cho từng tùy chọn, LIME_DYE để lưu hoặc xác nhận, CLOCK đang tải, OAK_SIGN danh sách trống, RED_DYE báo lỗi.
- Chest GUI dự phòng trong config.yml kích thước 54 ô với nền BLACK_STAINED_GLASS_PANE: gồm friend-gui với các vật phẩm PLAYER_HEAD, BARRIER, ARROW, HOPPER, OAK_SIGN, GRAY_DYE. Menu suggestion-gui thêm EMERALD làm mới và COMPARATOR mở riêng tư. Menu profile-gui hiển thị PLAYER_HEAD thông tin chính, WRITABLE_BOOK trạng thái, NAME_TAG mạng xã hội, COMPASS online toàn mạng, AMETHYST_SHARD hiển thị số dư Shards. Menu privacy-gui gồm NAME_TAG, LIME_DYE, COMPASS, CLOCK, EXPERIENCE_BOTTLE, AMETHYST_SHARD, BLAZE_POWDER, PLAYER_HEAD, SPYGLASS, WRITABLE_BOOK, BARRIER để bật tắt từng quyền hiển thị.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Proxy mạng LeDatNetwork trên proxy-1: đồng bộ trạng thái online toàn mạng, truyền mẫu metrics qua kênh ledatnetwork:main và ledatnetwork:metrics, thực hiện chuyển máy chủ khi người chơi nhấn nút Vào cùng server trong thẻ bạn bè.
- PlaceholderAPI: cung cấp placeholder %ledatnetwork_network_online% trong giao diện hồ sơ và theo dõi chỉ số cache PAPI qua lệnh /ledatnetwork status. Đồng thời gọi placeholder %ledat_shards_shards% từ plugin tiền tệ Shards trên giao diện profile-gui.
- Plugin kinh tế hỗ trợ lệnh eco: thực thi lệnh console eco give cho cả hai người chơi khi đạt mốc chuỗi bạn bè 10 ngày.
- Plugin rương thưởng hỗ trợ lệnh crate: thực thi lệnh console crate key give với loại chìa khóa rare khi đạt mốc chuỗi bạn bè 30 ngày.
- LuckPerms: được cấu hình làm nguồn kiểm tra quyền bảo vệ cho các nhóm owner, admin, staff và lắng nghe sự kiện LuckPerms trong module admin-security, nhưng hiện module này đang tắt.
- Plugin xác thực đăng nhập: kiểm tra trạng thái đăng nhập trước khi cho phép dùng tính năng xã hội qua thông báo auth-required và loại trừ lệnh login, register, reg, l khỏi bộ đếm command-tracking.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc tệp JAR trong lúc kiểm toán: descriptor của LeDatNetwork-Backend-1.0.0.jar trả về lỗi unpack requires a buffer of 32 bytes nên không đọc được plugin.yml, paper-plugin.yml, danh sách phụ thuộc và quyền khai báo trong mã đóng gói. Cần kiểm tra lại tệp JAR gốc trên máy chủ thực tế trước khi nâng cấp.
- Kết nối cơ sở dữ liệu tắt SSL: cấu hình database đang đặt ssl là false và leak-detection-ms là 0. Nếu máy chủ MySQL không nằm trong mạng nội bộ cách ly hoàn toàn, dữ liệu người chơi và chỉ số vận hành có nguy cơ lộ lọt khi truyền qua mạng.
- Module bảo vệ quyền quản trị đang tắt: admin-security.enabled là false dù đã cấu hình danh sách bảo vệ cho owner, admin, staff, OP và kiểm tra IP qua Discord. Nếu không có lớp bảo vệ thay thế ở tầng Proxy hoặc tường lửa, tài khoản có quyền cao sẽ không được watchdog này kiểm soát.
- Mốc thưởng chuỗi bạn bè cấp cao chưa hoàn thiện: các mốc 60, 90, 120, 150 và 200 ngày đều có danh sách rewards rỗng, khiến người chơi duy trì chuỗi dài hạn sau mốc 30 ngày không nhận được thêm phần thưởng.
- Phụ thuộc lệnh cục bộ khi phát thưởng chuỗi: lệnh eco give và crate key give chạy trực tiếp trên server backend với tên rương rare. Cần kiểm tra tên crate rare có tồn tại trên server Tu Tiên và xác nhận cơ chế chống phát trùng thưởng khi hai người chơi đổi server gần mốc 10 phút.
- Quản lý lưu trữ dữ liệu session và hàng đợi: session-retention-days đặt bằng 0 và tracking retention-days là 30 ngày, trong khi pool kết nối DB chỉ có 2 kết nối và 2 luồng xử lý cho hàng đợi tối đa 20000 tác vụ. Khi lượng người chơi đông, cần theo dõi chỉ số queue và rejected qua lệnh /ledatnetwork status.
- Cấu hình giao diện song song dễ gây nhầm lẫn: có sự tồn tại đồng thời của social-ui.yml ở chế độ MODERN và các khối friend-gui, suggestion-gui, profile-gui, privacy-gui trong config.yml kèm một tệp sao lưu cũ đuôi .pre-db-20261020-075112. Khi chỉnh sửa giao diện cần xác định rõ màn hình nào đọc từ social-ui.yml và màn hình nào đọc từ config.yml.
- Còn nguyên tên thương hiệu cũ và tiếng Việt trong cấu hình: plugin dùng tên LeDatNetwork, kênh ledatnetwork:main, placeholder %ledatnetwork_network_online%, %ledat_shards_shards% và toàn bộ giao diện, thông báo viết bằng tiếng Việt. Cần lưu ý yếu tố này nếu có kế hoạch chuẩn hóa đa ngôn ngữ hoặc tái cấu trúc thương hiệu.
