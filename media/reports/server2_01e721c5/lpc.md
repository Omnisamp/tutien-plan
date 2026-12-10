# Kênh Báo Cáo Plugin: LPC (server2_01e721c5)

- **Mã kênh (Unit ID)**: `lpc`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `LPC-3.7.1.jar`
- **Nhóm chức năng**: Định dạng khung chat (Chat Formatting)
- **Trạng thái**: Đã hoàn tất kiểm tra dữ liệu trích xuất và file cấu hình thực tế plugins/LPC/config.yml. Phát hiện lỗi đọc metadata của file JAR LPC-3.7.1.jar và một số điểm cần tối ưu trong định dạng tin nhắn.

## 1. Vai Trò & Tóm Tắt
LPC (phiên bản LPC-3.7.1.jar) là plugin định dạng khung chat dựa trên LuckPerms và PlaceholderAPI, phụ trách ghép danh hiệu cá nhân, cảnh giới tu tiên, tên bang hội, tiền tố và hậu tố quyền hạn cùng màu chữ theo bậc VIP vào mỗi dòng chat của người chơi.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong lối chơi TuTien Skyblock, LPC là lớp hiển thị giao tiếp chính trên kênh chat chung. Plugin giúp người chơi thể hiện ngay tiến trình tu luyện qua cảnh giới TuTien, vị thế tập thể qua tên Bang Hội, danh hiệu cá nhân từ DeluxeTags và đặc quyền nhận diện màu sắc theo các gói VIP (vip8, vip9, vip10).

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Định dạng chat mặc định (chat-format): "\n&f%deluxetags_tag% %tutien_canhgioi_full% %banghoi_clan_customname% {prefix}{displayname}&r: &r{suffix}{message}\n", chèn ký tự xuống dòng ở cả đầu và cuối mỗi tin nhắn.
- Dòng cấu hình cũ được comment lại trong config.yml: "#chat-format: "&f%banghoi_clan_customname% &f%tutien_canhgioi_full% {prefix}{displayname} %deluxetags_tag%&r: &r{suffix}{message}"", cho thấy server đã từng đổi thứ tự hiển thị để đưa tag DeluxeTags lên vị trí đầu dòng chat.
- Định dạng chat riêng theo nhóm LuckPerms (group-formats) áp dụng cho 3 bậc VIP cao: vip10 và vip9 đều dùng mã màu hex xanh dương nhạt &#87b5ff cho cả {displayname} và {message}, trong khi vip8 dùng mã màu hex vàng sáng &#ffde26 cho cả {displayname} và {message}.
- Thông báo xóa khung chat (clear-chat-message): "&7Chat has been cleared by a staff member.", hiện vẫn giữ nguyên tiếng Anh mặc định.
- Hai mẫu ví dụ cho nhóm default và admin ở phần group-formats đang được comment, không kích hoạt trên server.

## 4. Lệnh & Quyền Chính
- Lệnh (ghi nhận từ chú thích trong plugins/LPC/config.yml): /lpc reload (tải lại file config.yml), /lpc clear (xóa khung chat cho toàn bộ người chơi), /lpc debug <player> (kiểm tra thông tin prefix và suffix đã phân giải của một người chơi).
- Quyền hạn (ghi nhận từ chú thích trong plugins/LPC/config.yml): lpc.reload, lpc.clearchat, lpc.debug, lpc.colorcodes (cho phép dùng mã màu & trong tin nhắn), lpc.rgbcodes (cho phép dùng mã màu hex &#rrggbb trong tin nhắn).
- Lưu ý dữ liệu JAR: không trích xuất được danh sách commands và permissions trực tiếp từ plugin.yml bên trong LPC-3.7.1.jar do lỗi giải nén descriptor (unpack requires a buffer of 32 bytes).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Thư mục plugins/LPC chỉ chứa duy nhất 1 file là plugins/LPC/config.yml (2,254 bytes, 44 dòng). Không có vật phẩm, rương, tỷ lệ, menu GUI, lệnh gameplay, thế giới, quái vật hay shop nào được cấu hình bên trong plugin này.

## 6. Liên Kết Hệ Sinh Thái Plugin
- LuckPerms: cung cấp nhóm quyền (vip8, vip9, vip10) để kích hoạt group-formats và cung cấp hai biến {prefix}, {suffix} trong chuỗi định dạng chat.
- PlaceholderAPI: phân giải 3 placeholder gắn ngoài trong chuỗi chat-format và group-formats gồm %deluxetags_tag%, %tutien_canhgioi_full% và %banghoi_clan_customname%.
- DeluxeTags: hiển thị danh hiệu cá nhân của người chơi ở đầu dòng tin nhắn qua %deluxetags_tag%.
- Hệ thống TuTien (TuTienLevel, TuTienCore): hiển thị đầy đủ cảnh giới tu tiên của người chơi ngay trên khung chat qua %tutien_canhgioi_full%.
- BangHoi: hiển thị tên bang hội tùy chỉnh của người chơi trước phần tiền tố và tên qua %banghoi_clan_customname%.
- Các plugin cùng luồng xử lý chat trên server: Essentials (cung cấp {displayname}), InteractiveChat, AntiSpam, HeadsChat và ChatHeadFont cần phối hợp thứ tự ưu tiên sự kiện chat với LPC.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc metadata từ file JAR: bước quét LPC-3.7.1.jar (11,720 bytes) gặp lỗi "unpack requires a buffer of 32 bytes" khiến jar_descriptor không đọc được plugin.yml. Cần kiểm tra lại file JAR gốc trên server để chắc chắn file không bị hỏng, tải thiếu dung lượng hoặc gặp vấn đề tương thích khi chạy trên Purpur 1.21.11.
- Trùng lặp màu sắc giữa vip9 và vip10: hai nhóm vip9 và vip10 trong group-formats có chuỗi cấu hình giống hệt nhau với mã màu &#87b5ff cho {displayname} và {message}, làm giảm khả năng phân biệt trực quan giữa VIP 9 và VIP 10 nếu không dựa vào {prefix}. Các nhóm VIP thấp hơn hoặc nhóm quản trị (staff, admin) hiện chưa có định dạng riêng.
- Dư khoảng trắng và trôi khung chat: việc đặt \n ở cả đầu lẫn cuối chuỗi chat khiến hai tin nhắn liên tiếp tạo ra 2 dòng trống chen giữa, làm khung chat trôi rất nhanh và khó theo dõi khi đông người. Ngoài ra, nếu người chơi chưa có DeluxeTag hoặc chưa vào Bang Hội khiến placeholder trả về chuỗi rỗng, các dấu cách cố định giữa các placeholder vẫn tồn tại và làm lệch lề đầu dòng.
- Chưa đồng bộ ngôn ngữ tiếng Việt: giá trị clear-chat-message vẫn để nguyên tiếng Anh "&7Chat has been cleared by a staff member.", chưa Việt hóa cho đồng bộ với trải nghiệm server Tu Tiên.
- Rủi ro xung đột luồng sự kiện chat: server đang cài đồng thời nhiều plugin can thiệp vào chat như Essentials, InteractiveChat, AntiSpam, HeadsChat và ChatHeadFont. Cần xác nhận EssentialsChat đã được tắt và kiểm tra thứ tự EventPriority để không xảy ra lỗi định dạng chồng chéo hoặc hỏng tính năng hiển thị vật phẩm của InteractiveChat, đồng thời kiểm tra khả năng hiển thị mã hex &#rrggbb cho người chơi Bedrock qua Geyser-Spigot.
