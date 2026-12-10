# Kênh Báo Cáo Plugin: LPC (server1_7943d656)

- **Mã kênh (Unit ID)**: `lpc`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `LPC-3.7.1.jar`
- **Nhóm chức năng**: Quản lý và định dạng kênh chat (LuckPerms Chat Formatter)
- **Trạng thái**: Đang hiện diện và có cấu hình tùy biến cho server Tu Tiên (có tệp LPC-3.7.1.jar và plugins/LPC/config.yml), nhưng phát hiện lỗi đọc descriptor JAR khi trích xuất metadata và dấu hiệu thiếu plugin/expansion đi kèm cho placeholder %deluxetags_tag%.

## 1. Vai Trò & Tóm Tắt
LPC (phiên bản 3.7.1) là plugin quản lý và định dạng khung chat nhẹ kết hợp với LuckPerms và PlaceholderAPI trên server1_7943d656 (Purpur 1.21.11). Toàn bộ plugin chỉ sử dụng duy nhất 1 tệp cấu hình plugins/LPC/config.yml để ghép cảnh giới tu tiên, prefix/suffix từ LuckPerms, tag danh hiệu và nội dung tin nhắn của người chơi.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong gameplay của server Tu Tiên / MMORPG Cultivation, LPC đảm nhiệm vai trò định dạng kênh chat công cộng để thể hiện danh tính và tiến trình nhân vật ngay khi giao tiếp. Cụ thể, mỗi tin nhắn chat sẽ tự động gắn cảnh giới tu luyện (%tutien_realm_name%) ở đầu dòng, kết hợp cấp bậc hoặc danh hiệu từ LuckPerms ({prefix}, {suffix}) và thẻ tag (%deluxetags_tag%). Điều này giúp người chơi dễ nhận biết thực lực, cảnh giới, vai trò (như admin, staff hoặc các cấp bậc tu luyện/hội viên) của người đang nói chuyện trong server.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Định dạng chat toàn cục (chat-format): Đang cấu hình chuỗi "&7[&e%tutien_realm_name%&7] {prefix}{displayname} %deluxetags_tag%&r: &r{suffix}{message}". Hiển thị cảnh giới tu luyện ở đầu dòng, tiếp đến prefix từ LuckPerms, tên hiển thị, tag danh hiệu, dấu hai chấm, suffix từ LuckPerms và nội dung tin nhắn.
- Định dạng chat cũ đã tắt (bị comment trong config.yml): "#chat-format: \"&f%banghoi_clan_customname% &f%tutien_canhgioi_full% {prefix}{displayname} %deluxetags_tag%&r: &r{suffix}{message}\"". Cho thấy server từng thử hiển thị tên bang hội và cảnh giới đầy đủ nhưng đã chuyển sang mẫu gọn hơn.
- Định dạng theo nhóm quyền (group-formats): Đang để trống toàn bộ (các dòng mẫu default và admin đều bị comment), tức mọi nhóm quyền dùng chung một định dạng chat-format duy nhất.
- Thông báo xóa chat (clear-chat-message): Giữ giá trị mặc định tiếng Anh "&7Chat has been cleared by a staff member.".

## 4. Lệnh & Quyền Chính
- Lệnh /lpc reload - Tải lại tệp cấu hình plugins/LPC/config.yml (quyền lpc.reload, theo chú thích trong config.yml vì jar_descriptor không đọc được từ tệp JAR).
- Lệnh /lpc clear - Xóa toàn bộ khung chat của người chơi trên server (quyền lpc.clearchat, theo chú thích trong config.yml).
- Lệnh /lpc debug <player> - Kiểm tra thông tin prefix và suffix đã phân giải cho một người chơi cụ thể (quyền lpc.debug, theo chú thích trong config.yml).
- Quyền lpc.colorcodes - Cho phép người chơi dùng mã màu truyền thống dạng & trong tin nhắn chat (theo chú thích trong config.yml).
- Quyền lpc.rgbcodes - Cho phép người chơi dùng mã màu hex dạng &#rrggbb trong tin nhắn chat (theo chú thích trong config.yml).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương quà (crates), tỷ lệ rơi (drop rate), menu GUI, thế giới (worlds), quái vật (mobs) hay cửa hàng (shop) nào trong dữ liệu plugin LPC.
- Thư mục plugins/LPC chỉ chứa duy nhất 1 tệp cấu hình là plugins/LPC/config.yml (dung lượng 1,797 bytes, 41 dòng) cùng tệp thực thi plugins/LPC-3.7.1.jar (dung lượng 13,852 bytes).

## 6. Liên Kết Hệ Sinh Thái Plugin
- LuckPerms: Nguồn cung cấp chính cho {prefix} và {suffix} trong chat-format (cùng các biến {prefixes}, {suffixes}, {username-color}, {message-color} được hỗ trợ theo tài liệu cấu hình).
- TuTienCore: Cung cấp placeholder %tutien_realm_name% để hiển thị cảnh giới tu tiên của người chơi ngay trước tên trên kênh chat (đồng bộ với các giao diện dialog như tt-ui-menu.yml và tt-ui-hoso.yml trong plugins/TuTienCore/dialogs/). Dòng cấu hình cũ cũng từng gọi %tutien_canhgioi_full%.
- PlaceholderAPI: Trung gian phân giải %tutien_realm_name% và %deluxetags_tag% bên trong chat-format của LPC.
- DeluxeTags (dấu vết cấu hình chưa khớp plugin): chat-format đang gọi %deluxetags_tag%, nhưng trong danh sách thư mục plugins/ của server1_7943d656 không có thư mục DeluxeTags và không có thư mục plugins/PlaceholderAPI/expansions.
- BangHoi: Được nhắc tới ở dòng comment cũ qua biến %banghoi_clan_customname% (tương ứng khóa clan_customname trong plugins/BangHoi/config.yml), hiện không kích hoạt trong chat-format.
- InteractiveChat và Essentials: Server có cài đặt InteractiveChat (cấu hình UsePaperModernChatEvent: false, độ ưu tiên lắng nghe Chat: HIGH) và Essentials (có mục chat.format mặc định '<{DISPLAYNAME}> {MESSAGE}' trong plugins/Essentials/config.yml). Cần theo dõi tương tác sự kiện chat giữa LPC và hai plugin này.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi trích xuất metadata tệp JAR: Khi đọc plugins/LPC-3.7.1.jar (13,852 bytes), công cụ phân tích báo lỗi "unpack requires a buffer of 32 bytes" khiến toàn bộ thông tin plugin.yml/paper-plugin.yml (name, version, main, commands, permissions) không đọc được. Cần kiểm tra trực tiếp tệp JAR trên máy chủ xem file có bị hỏng hoặc cắt cụt trong quá trình tải hay không, hoặc lỗi nằm ở bộ đọc zip/descriptor của hệ thống audit.
- Placeholder %deluxetags_tag% có nguy cơ hiển thị lỗi hoặc để lại chuỗi thô: Trong chat-format đang bật %deluxetags_tag%, nhưng kiểm tra thư mục plugins/ của snapshot không thấy plugin DeluxeTags và cũng không có thư mục plugins/PlaceholderAPI/expansions. Nếu server thực tế không có plugin hoặc expansion nào cung cấp placeholder này, người chơi sẽ bị hiện nguyên chữ "%deluxetags_tag%" sau tên khi chat, hoặc sinh ra khoảng trắng thừa trước dấu hai chấm.
- Thông báo hệ thống chưa được Việt hóa: Khóa clear-chat-message vẫn để nguyên văn tiếng Anh "&7Chat has been cleared by a staff member.", chưa đồng bộ với trải nghiệm tiếng Việt của các plugin Tu Tiên trên server.
- Chưa phân tách định dạng theo nhóm quyền (group-formats): Toàn bộ nhóm quyền hiện dùng chung một chat-format duy nhất. Nếu đội ngũ vận hành (Admin, Mod, Staff) hoặc các nhóm VIP cần màu chữ tin nhắn hay bố cục khác biệt để tránh nhầm lẫn với người chơi thường, hiện tại chưa được thiết lập.
- Tương thích sự kiện chat trên Purpur 1.21.11 và InteractiveChat: LPC sử dụng cơ chế định dạng chat cũ dựa trên mã màu & và &#rrggbb, trong khi server chạy Purpur 1.21.11 kèm InteractiveChat (đang đặt UsePaperModernChatEvent: false và độ ưu tiên Chat: HIGH) cùng Essentials. Cần kiểm tra thực tế trong game khi dùng [item], [inv], mention và mã màu hex để đảm bảo không bị đè định dạng hoặc mất thẻ tương tác của InteractiveChat.
