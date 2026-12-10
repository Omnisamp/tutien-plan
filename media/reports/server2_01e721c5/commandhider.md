# Kênh Báo Cáo Plugin: CommandHider (server2_01e721c5)

- **Mã kênh (Unit ID)**: `commandhider`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `CommandHider-1.2.jar`
- **Nhóm chức năng**: Bảo mật và Quản lý gợi ý lệnh (Command Hider / Tab-Completion Filter)
- **Trạng thái**: Đang bật và hoạt động (TabCompletionFilter.enabled: true), cấu hình gọn nhưng tồn tại 4 lệnh khai báo trùng lặp trong danh sách trắng, chưa dùng custom_whitelists, thông báo chưa Việt hóa và tệp JAR gặp lỗi đọc descriptor khi quét.

## 1. Vai Trò & Tóm Tắt
CommandHider (phiên bản 1.2) đóng vai trò bộ lọc gợi ý lệnh (Tab-completion filter) cho cụm server TuTien Skyblock Purpur 1.21.11, ẩn các lệnh hệ thống khỏi khung gợi ý chat và chỉ cho phép hiển thị 63 lệnh gameplay cốt lõi.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong gameplay TuTien Skyblock, CommandHider giúp làm gọn khung gợi ý lệnh khi người chơi gõ dấu gạch chéo và bấm Tab, chỉ hiển thị 63 lệnh thiết yếu phục vụ sinh tồn Skyblock, tu luyện (đột phá, độ kiếp, linh căn, thể chất, bí cảnh, leo tháp), mua bán (shop, shopxu, ah, trade) và tiện ích cá nhân, đồng thời hạn chế người chơi dò xem danh sách plugin và lệnh quản trị nội bộ qua khung gợi ý của client.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Bộ lọc gợi ý lệnh (TabCompletionFilter.enabled: true): ẩn toàn bộ lệnh khỏi khung gợi ý và tự động hoàn thiện bằng phím Tab đối với người chơi thường, chỉ giữ lại các lệnh nằm trong danh sách cho phép và tự động cho phép luôn các lệnh con (subcommands) đi kèm.
- Danh sách cho phép mặc định (default_whitelist): gồm 67 dòng cấu hình (63 lệnh duy nhất) áp dụng chung cho mọi người chơi không có OP, không có quyền miễn trừ và không thuộc custom whitelist có include_default bằng false.
- Danh sách cho phép tùy chỉnh theo nhóm quyền (custom_whitelists): hiện đang để trống (custom_whitelists: []), chưa phân tách danh sách lệnh hiển thị riêng cho từng cấp bậc VIP hoặc đội ngũ quản trị.
- Thông báo của plugin (messages): giữ nguyên bản tiếng Anh mặc định gồm reload_success ("&dCommandHider &econfiguration reloaded &asuccessfully&e.") và no_permission ("&cYou do not have permission to use this command.").

## 4. Lệnh & Quyền Chính
- Quyền miễn lọc TabCompletionFilter theo chú thích trong config.yml: commandhider.tabcompletionfilter.exempt (hoặc người chơi có quyền OP).
- Quyền mẫu cho danh sách tùy chỉnh custom_whitelists (đang để chú thích ví dụ trong config.yml): commandhider.custom.1, commandhider.custom.2.
- Ghi chú trích xuất JAR: tệp CommandHider-1.2.jar (45241 bytes) gặp lỗi đọc descriptor khi quét (unpack requires a buffer of 32 bytes), nên danh sách lệnh và quyền khai báo trong plugin.yml chưa được đọc tự động từ JAR.
- 63 lệnh hợp lệ duy nhất (trên tổng số 67 dòng khai báo) được mở gợi ý Tab trong TabCompletionFilter.default_whitelist: spawn, msg, tell, warp, info, tpa, caidat, dt, cg, tpaccept, menu, tuluyen, kholinhduoc, thechat, linhcan, dotpha, dokiep, shopxu, shop, tiendao, is, ti, tutorial, ah, pet, napthe, mocnap, heal, hat, sb, bangthongtin, fix, fixall, enderchest, craft, nangcapskill, skill, canhgioi, lt, ct, huongdan, ignore, nhapthan, rebirth, trash, thungrac, trangbi, trade, banghoi, gamble, huynv, daothong, nhiemvu, membership, naplandau, tuyendung, nick, bicanh, trungthu, nguyetlo, daolu, leothap, loathegioi.
- 4 lệnh bị khai báo trùng lặp 2 lần trong default_whitelist: info (dòng 21 và 54), msg (dòng 18 và 71), napthe (dòng 42 và 73), mocnap (dòng 43 và 74).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Cấu hình config.yml của CommandHider chỉ quản lý bộ lọc gợi ý lệnh (Tab completion) và 2 dòng thông báo, không chứa định nghĩa vật phẩm, rương (crates), tỷ lệ rơi đồ, bảng giá cửa hàng, quái vật hay tên thế giới cụ thể.
- Nhóm lệnh mở menu, giao diện và cửa hàng được giữ lại trong gợi ý Tab gồm: menu, caidat, tutorial, huongdan, shop, shopxu, ah, bangthongtin, trangbi, kholinhduoc, napthe, mocnap, naplandau, membership, bicanh, leothap, nguyetlo, daolu.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Tích hợp gợi ý lệnh cho hệ thống Skyblock (SuperiorSkyblock2): mở gợi ý các lệnh đảo gồm is, ti, tiendao để người chơi thao tác nhanh trên đảo.
- Tích hợp gợi ý lệnh cho hệ thống Tu Tiên và RPG (TuTien, Turtle, Rozen): giữ lại các lệnh đặc thù gồm tuluyen, kholinhduoc, thechat, linhcan, dotpha, dokiep, canhgioi, lt, ct, dt, cg, nangcapskill, skill, nhapthan, rebirth, trangbi, banghoi, daothong, nhiemvu, huynv, bicanh, leothap, nguyetlo, daolu.
- Tích hợp gợi ý lệnh cho hệ thống Kinh tế, Giao dịch, Tiện ích và Sự kiện: mở gợi ý các lệnh spawn, warp, tpa, tpaccept, msg, tell, ignore, menu, tutorial, huongdan, caidat, shop, shopxu, ah, trade, gamble, pet, napthe, mocnap, naplandau, membership, tuyendung, trungthu, heal, hat, sb, bangthongtin, fix, fixall, enderchest, craft, trash, thungrac, nick, loathegioi.
- Phụ thuộc gián tiếp vào hệ thống phân quyền (như LuckPerms) để cấp quyền miễn trừ commandhider.tabcompletionfilter.exempt cho quản trị viên hoặc kích hoạt custom_whitelists nếu mở rộng về sau.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Chỉ ẩn gợi ý Tab, không chặn thực thi lệnh: theo mô tả và cấu hình trong config.yml, plugin chỉ thực hiện TabCompletionFilter (ẩn gợi ý và Tab-complete). Người chơi vẫn có thể gõ trực tiếp các lệnh ẩn như /pl, /plugins, /ver, /about hoặc /bukkit:help nếu không được chặn quyền ở plugin phân quyền và cấu hình Purpur/Spigot.
- Trùng lặp dữ liệu trong default_whitelist: có 4 lệnh bị lặp lại 2 lần là info (dòng 21, 54), msg (dòng 18, 71), napthe (dòng 42, 73) và mocnap (dòng 43, 74), làm dư thừa 4 dòng trên tổng số 67 mục. Cần dọn gọn để dễ kiểm soát khi cập nhật lệnh mới.
- Chưa phân tầng danh sách lệnh theo cấp bậc (custom_whitelists: []): mọi người chơi không có OP hoặc quyền miễn trừ đều thấy chung 63 lệnh, bao gồm cả các lệnh thường gắn với quyền VIP hoặc nạp thẻ như heal, hat, fix, fixall, nick, enderchest, craft, membership. Nếu người chơi thường thấy gợi ý nhưng bấm không có quyền sẽ gây hụt hẫng trải nghiệm. Ngược lại, nhân sự hỗ trợ không có OP nếu chưa được cấp commandhider.tabcompletionfilter.exempt sẽ bị ẩn cả lệnh kiểm tra và hỗ trợ.
- Chưa đồng bộ Việt hóa thông báo: 2 chuỗi messages.reload_success và messages.no_permission vẫn giữ tiếng Anh mặc định, trong khi toàn bộ nhóm lệnh gameplay được mở gợi ý đều dùng tên tiếng Việt đặc thù của server Tu Tiên.
- Lỗi đọc metadata tệp JAR: CommandHider-1.2.jar (45241 bytes) báo lỗi unpack requires a buffer of 32 bytes khi trích xuất plugin.yml. Cần kiểm tra lại tính toàn vẹn của tệp JAR trên máy chủ thực tế và xác minh khả năng tương thích của CommandHider 1.2 với hệ thống gửi cây lệnh Brigadier trên Purpur 1.21.11.
- Cần đối chiếu danh sách lệnh đang mở với tình trạng thực tế của các plugin khác: trong default_whitelist có các lệnh sự kiện hoặc tính năng đặc thù như trungthu, gamble, tuyendung, loathegioi, napthe, mocnap, naplandau; cần rà soát để gỡ bỏ các lệnh của tính năng đã tắt hoặc sự kiện đã kết thúc.
