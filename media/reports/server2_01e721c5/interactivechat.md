# Kênh Báo Cáo Plugin: InteractiveChat (server2_01e721c5)

- **Mã kênh (Unit ID)**: `interactivechat`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `InteractiveChat-2026.1.0.0.jar`
- **Nhóm chức năng**: Chat & Tương tác người chơi (Chat Enhancement / Interactive Placeholders)
- **Trạng thái**: Hoạt động bình thường ở mức cấu hình mặc định, dữ liệu SQLite (~12.17 MB) cho thấy plugin được sử dụng thường xuyên trên server, nhưng chưa được Việt hóa và chưa tinh chỉnh chống spam chat hay loại bỏ các placeholder mẫu mặc định.

## 1. Vai Trò & Tóm Tắt
InteractiveChat phiên bản 2026.1.0.0 là plugin bổ trợ chat tương tác (gửi vật phẩm, túi đồ, ender chest, tag người chơi và custom placeholder) đang chạy trên node Purpur 1.21.11 với cấu hình gần như mặc định nguyên bản từ nhà phát triển.

## 2. Dùng Cho Việc Gì Trong Gameplay
InteractiveChat đóng vai trò lớp nâng cao trải nghiệm giao tiếp và khoe tài sản trong kênh chat của server TuTien Skyblock. Người chơi dùng plugin này để khoe trang bị TuTien/MMOItems đang cầm ([item], [i]), khoe toàn bộ túi đồ ([inv], [inventory]) hoặc rương Ender ([ender], [e]) để giao dịch, khoe đồ hoặc hỏi giá ngay trong khung chat mà không cần gặp mặt trực tiếp. Ngoài ra, người chơi còn có thể tag nhau bằng @ để thu hút sự chú ý (có âm thanh, title, toast và bossbar), xem nhanh thông tin số dư tiền ([money]), tọa độ đảo ([pos]), thời gian và ping, hoặc bấm vào tên người khác để nhắn tin riêng nhanh bằng /msg.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Hệ thống lưu trữ và hiệu năng: Sử dụng SQLITE (storage.yml, file cơ sở dữ liệu .db kích thước khoảng 12.17 MB) và thread pool xử lý chat bất đồng bộ với AsyncChatThreadPoolExecutorCoreSize là 8, AsyncChatThreadPoolExecutorMaxSize là 16.
- Cấu hình mạng và gói tin 1.19.1+: Bật ForceUnsignedChatPackets, ForceUnsignedChatCommandPackets và HideServerUnsignedStatus để loại bỏ cảnh báo chữ ký chat và giữ tương thích chỉnh sửa tin nhắn trên Purpur 1.21.11. Chế độ Bungeecord đang tắt (false), UsePaperModernChatEvent đang tắt (false).
- Hiển thị vật phẩm, túi đồ và Ender Chest trong chat (ItemDisplay): Bật cả 3 tính năng [item]/[i], [inv]/[inventory], [ender]/[e] với thời gian hết hạn xem GUI là 5 phút, không cooldown (Cooldown: 0), cho phép chia sẻ ngay cả khi tay không (AllowAir: true), bật xem trước bản đồ (PreviewMaps: true) và bật HoverableItemsTranslation để biến tooltip vật phẩm trong tin nhắn hệ thống thành nút mở GUI xem trước.
- Nhắc tên người chơi (Mentions): Bật AllowMention với tiền tố @ và cooldown 3 giây. Khi bị tag, người nhận thấy âm thanh ENTITY_EXPERIENCE_ORB_PICKUP, Title Mentioned trong 1.5 giây, Subtitle tên người tag, Toast thông báo và BossBar màu YELLOW (6.0 giây). Hỗ trợ @here và @everyone vì DisableHere và DisableEveryone đều đang là false.
- Tương tác tên người chơi và Tab Completion: Bật UsePlayerNameInteraction (ghi đè cả HoverEvent và ClickEvent gốc, phân biệt hoa thường CaseSensitive: true). Khi rê chuột vào tên người chơi trong chat sẽ hiện World, Biome, Health và Ping; khi bấm vào sẽ điền sẵn lệnh /msg %player_name% . Bật ChatTabCompletions và PlayerNameToolTip hiển thị %vault_prefix%%player_name%.
- CustomPlaceholders: Giữ nguyên 7 placeholder mặc định gồm [money]/[m], [loohpjames], [gametime], [match:<Text>], [time], [pos] và [ping]. Tính năng Commands trong chat ([{Command}]) đang tắt (Enabled: false), AllowRGBTags và AllowFontTags đang tắt (false).

## 4. Lệnh & Quyền Chính
- Ghi chú trích xuất: File plugin.yml bên trong InteractiveChat-2026.1.0.0.jar bị lỗi giải nén khi trích xuất (unpack requires a buffer of 32 bytes), nên danh sách lệnh và quyền đầy đủ từ descriptor không có trong dữ liệu. Dưới đây là các lệnh và quyền được ghi nhận trực tiếp trong config.yml.
- Lệnh được nhắc tới trong config.yml: /ic events (mở menu sự kiện tin nhắn gần đây dành cho người chơi Bedrock qua Floodgate).
- Lệnh tương tác được cấu hình cho sự kiện click trong chat: /msg %player_name% (khi bấm vào tên người chơi), /pay %player_name% (khi bấm vào placeholder [money]), và /me $1 (khi bấm vào placeholder [match:<Text>]).
- Quyền được nhắc tới trong config.yml: UseCustomPlaceholderPermissions đang đặt false, tức là không yêu cầu quyền riêng theo mẫu interactivechat.module.custom.<so_thu_tu> (ví dụ interactivechat.module.custom.1) cho 7 custom placeholder.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu xem vật phẩm cầm tay ([item] hoặc [i]): Tiêu đề GUI là '%player_name%''s Item', khung viền dùng BLACK_STAINED_GLASS_PANE và WHITE_STAINED_GLASS_PANE. Tên hiển thị trong chat là '&f[&f{Item} &bx{Amount}&f]' hoặc '&f[&f{Item}&f]'. Tương tự có GUI 'Item Preview' cho HoverableItemsTranslation.
- Menu xem túi đồ ([inv] hoặc [inventory]): Tiêu đề GUI là '%player_name%''s Inventory', dùng Layout 0, đầu người chơi SkullDisplayName là '&e%player_name%', khung viền BLACK_STAINED_GLASS_PANE và WHITE_STAINED_GLASS_PANE.
- Menu xem Ender Chest ([ender] hoặc [e]): Tiêu đề GUI là '%player_name%''s Ender Chest', hiển thị trong chat là '&f[&d%player_name%''s Ender Chest&f]'. Menu xem thùng chứa bên trong túi đồ có ContainerViewTitle là 'Container Contents'.
- Menu Bedrock (Floodgate): Tiêu đề 'Recent Chat Messages', nội dung 'Select Message', nút 'Run Suggested Command'.
- Vật phẩm thay thế khi lỗi đồng bộ Bungeecord (BungeecordUnknownItem): Dùng BARRIER với tên '&cUnknown Item {Type}' (không kích hoạt vì Bungeecord đang false).
- Không có rương quay thưởng (crate), shop, quái vật hay thế giới riêng trong cấu hình của InteractiveChat. Các từ khóa trong CustomPlaceholders gồm: [money] ([m]), [loohpjames], [gametime], [match:<Text>], [time], [pos], [ping].

## 6. Liên Kết Hệ Sinh Thái Plugin
- PlaceholderAPI: Sử dụng các placeholder như %player_name%, %player_world%, %player_biome_capitalized%, %player_health_rounded%, %player_max_health_rounded%, %player_colored_ping%, %player_world_time_24%, %server_time_dd/MM/yyyy HH:mm:ss zzz%, %player_x%, %player_y%, %player_z%, %vault_prefix%, %vault_eco_balance_commas% (chạy bất đồng bộ do ParsePAPIOnMainThread: false).
- Vault & Economy: Kết nối qua PlaceholderAPI để hiển thị prefix trong TabCompletion (%vault_prefix%) và số dư tiền tệ trong [money] (%vault_eco_balance_commas%).
- Essentials: Bật UseEssentialsNicknames: true để ưu tiên hiển thị biệt danh từ plugin Essentials.
- Geyser / Floodgate (Bedrock): Hỗ trợ menu BedrockEventsMenu (Title: Recent Chat Messages) cho người chơi Bedrock sử dụng /ic events để xem và chạy các sự kiện tương tác trong chat.
- Các hook mở rộng trong config.yml: EcoSetLoreOnMainThread và ExcellentEnchantsStripEnchantments đều đang đặt false. Trong các plugin khác trên server không thấy cấu hình tham chiếu trực tiếp tới tên InteractiveChat.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Chưa Việt hóa và thiếu đồng bộ chủ đề TuTien Skyblock: Toàn bộ phần Messages, ItemDisplay, Mention và Language (en_us) trong config.yml vẫn giữ nguyên tiếng Anh mặc định, chưa được chuyển sang tiếng Việt có dấu như các plugin khác trên server.
- Lỗ hổng spam và lạm dụng placeholder: MaxPlaceholders đang để -1 (không giới hạn số lượng placeholder trong 1 tin nhắn), UniversalCooldown là 0, Cooldown của [item], [inv], [ender], [money] đều là 0, và AllowAir là true. Người chơi có thể spam liên tục [inv], [item] hoặc nhồi nhiều placeholder vào 1 dòng chat gây nghẽn khung chat hoặc tăng tải tạo GUI xem trước (lưu trong RAM 5 phút mỗi lần).
- Rủi ro từ CustomPlaceholders mặc định chưa xóa: Mục '2' ([loohpjames]) vẫn để link quảng cáo tác giả https://loohpjames.com. Mục '4' ([match:<Text>]) cho phép bất kỳ ai gõ [match:noi_dung] để tạo nút bấm chạy lệnh /me noi_dung cho người click, là ví dụ mẫu không cần thiết và có thể bị lợi dụng troll chat.
- Rủi ro tương tác và bảo mật chat: DisableHere: false và DisableEveryone: false cho phép mọi người chơi tag @here hoặc @everyone gây âm thanh, title và bossbar hàng loạt nếu không chặn bằng quyền. Ngoài ra [pos] chia sẻ công khai tọa độ thực của người chơi, còn [money] hiển thị công khai số dư tiền của người gửi khi rê chuột.
- Thiếu cấu hình parse trong tin nhắn riêng và xung đột chat: CommandsToParse đang rỗng ([]), nên người chơi không dùng được [item] hay [inv] trong /msg hoặc kênh chat riêng. Đồng thời việc bật UsePlayerNameInteraction: true cùng OverrideOriginal (HoverEvent: true, ClickEvent: true) và EventPriorities ở mức HIGH có thể ghi đè tooltip/click event từ các plugin định dạng chat hoặc danh hiệu khác (như LPC, DeluxeTags, TuTien).
- Ghi chú kiểm tra tài nguyên và thông tin nhạy cảm: StorageType đang là SQLITE (file .db khoảng 12.17 MB, cần dọn dẹp định kỳ hoặc theo dõi kích thước), không sử dụng MySQL và mật khẩu trong mục MYSQL đã được ẩn an toàn ([REDACTED]). Cân nhắc tắt Updater: true trên môi trường production để tránh kiểm tra phiên bản ra ngoài.
