# Kênh Báo Cáo Plugin: TurtleBroadcast (server2_01e721c5)

- **Mã kênh (Unit ID)**: `turtlebroadcast`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `TurtleBroadcast-1.0-SNAPSHOT.jar`
- **Nhóm chức năng**: Thông báo server, Broadcast định kỳ và Loa Thế Giới (Custom Plugin hệ sinh thái Turtle/TuTien)
- **Trạng thái**: Đang hoạt động trên production với 3 file cấu hình và dữ liệu trong thư mục plugins/TurtleBroadcast (config.yml, gui.yml, world-speaker.json). Tính năng join-broadcast và tips đang bật, tính năng events đang tắt, Loa Thế Giới đã có lịch sử sử dụng thực tế từ người chơi.

## 1. Vai Trò & Tóm Tắt
TurtleBroadcast là plugin tùy chỉnh (custom) của hệ sinh thái Turtle/TuTien dùng để chuẩn hóa thông báo hệ thống qua khung chat Nexo và BossBar, quản lý thông báo vào server, phát mẹo hướng dẫn tu tiên định kỳ, và vận hành giao diện Loa Thế Giới thu phí Cổ Thạch.

## 2. Dùng Cho Việc Gì Trong Gameplay
Plugin này đảm nhiệm 4 vai trò chính trong trải nghiệm gameplay TuTien Skyblock: 1. Thay thế và làm đẹp thông báo chào mừng tân thủ / người chơi quay lại bằng khung đồ họa Nexo và BossBar. 2. Hướng dẫn người chơi mới các cơ chế đặc thù của server qua 19 mẹo tự động định kỳ (tu luyện tại /tuluyen, song tu khác giới, tu luyện nhóm 4 người cùng tông môn, săn yêu thú lấy linh thạch luyện khí ở Spawn, vượt Bí cảnh, giữ đạo tâm khi đột phá, độ kiếp /dokiep khi max cấp, quản lý tiên đảo /tiendao panel, tuyển thành viên /ti tuyen, vào tông môn /tongmon, tích lũy 50% tu vi khi offline, cửa hàng /xu, cài đặt /caidat, Discord discord.gg/minerua). 3. Cung cấp tính năng Loa Thế Giới (/loathegioi) cho phép tu sĩ trả phí Cổ Thạch để gửi thông điệp lên kênh toàn server (dùng để mua bán, rao đồ, tuyển người hoặc giao lưu) có xem lại lịch sử tin đã gửi. 4. Làm hạ tầng phát thông báo chung cho admin và các plugin sự kiện, bảng xếp hạng (TurtleTop, ajLeaderboards, TuTienLevel, TuTienCore).

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Định dạng khung chat broadcast nhiều dòng (format): sử dụng icon Nexo <glyph:full_head_broadcast_quest> cho dòng đầu, <glyph:line_broadcast> cho các dòng nối tiếp, kèm <shift:-2><shift:-2> và màu hex &#6CF6FF, thời gian trễ giữa các dòng line-delay-ticks là 20 ticks (1 giây) và chain-window-ticks là 10 ticks.
- Thông báo lệnh quản trị (admin-command): phát âm thanh minecraft:block.note_block.pling (kênh MASTER, volume 1.0, pitch 1.2) và hiển thị BossBar màu PURPLE, kiểu SOLID trong 10 giây với tiêu đề &#F6D365{message}.
- Thông báo người chơi vào máy chủ (join-broadcast): đang bật (enabled: true), ẩn thông báo mặc định của Minecraft (hide-vanilla-join-message: true), trễ 10 ticks, dùng icon <glyph:first_head_broadcast>, màu &#7DF9D4 và &#D8E7DE, âm thanh note_block.pling pitch 1.25. Phân biệt 2 chế độ: first-join (2 dòng chào mừng lần đầu vào thiên giới văn tự với {player}, {online} kèm BossBar PURPLE 8 giây "Tân tu sĩ: {player}") và join thường (1 dòng "{player} đã vào thiên giới.").
- Phát mẹo tự động định kỳ (broadcasts.tips): đang bật (enabled: true), chu kỳ 300 giây (5 phút), trễ ban đầu 10 giây, chọn ngẫu nhiên (random: true), màu vàng &#FFC749 và &#FFFC85, có 19 bộ thông báo hướng dẫn gameplay TuTien.
- Phát thông báo sự kiện tự động (broadcasts.events): đang tắt (enabled: false), chu kỳ 900 giây, trễ ban đầu 120 giây, BossBar màu GREEN trong 8 giây, hiện chỉ có 1 mẫu tin mặc định tiếng Anh "New event starts soon. Check /events for details.".
- Hệ thống Loa Thế Giới (World Speaker GUI và lịch sử JSON): mở bằng /loathegioi, cho phép người chơi soạn tin, xem trước, xác nhận trả phí bằng Cổ Thạch để phát thông báo toàn server và lưu lịch sử cùng hàng đợi vào world-speaker.json.

## 4. Lệnh & Quyền Chính
- Lệnh /loathegioi: Được ghi nhận trong gui.yml (lệnh tắt để mở giao diện Loa Thế Giới cho người chơi), trong tips của config.yml, và được whitelist trong plugins/CommandHider/config.yml.
- Lệnh turtlebroadcast:broadcast: Được gọi từ console bởi các plugin khác (TurtleTop, ajLeaderboards) để phát thông báo tổng kết bảng xếp hạng và sự kiện toàn máy chủ.
- Chi tiết khai báo commands và permissions trong plugin.yml của file TurtleBroadcast-1.0-SNAPSHOT.jar không trích xuất được do bộ phân tích JAR gặp lỗi "unpack requires a buffer of 32 bytes" (jar_descriptor trả về null và rỗng). Trong 3 file cấu hình tại thư mục TurtleBroadcast không có node khai báo permission cụ thể.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu Loa Thế Giới (gui.yml): kích thước 4 hàng (36 ô, slot 0 đến 35), tiêu đề "Loa Thế Giới", tự động xuống dòng mỗi 36 ký tự (message-wrap: 36). Không có rương quay, quái vật hay tỷ lệ rớt đồ trong dữ liệu plugin này.
- Khu vực lịch sử tin nhắn (slot 0 đến 26, gồm 27 ô): vật phẩm PAPER, tên "Tin nhắn của {author}", lore hiển thị nhãn "Loa thế giới đã gửi", nội dung {message} và mốc thời gian {time}.
- Nút soạn tin (compose - slot 30): vật phẩm NETHER_STAR, tên "Loa Thế Giới", lore hiển thị chi phí {cost} Cổ Thạch, thời lượng hiển thị {seconds} giây/tin, số tin trong hàng đợi {queue}, lệnh tắt /loathegioi và hướng dẫn bấm để soạn tin.
- Nút xác nhận gửi (confirm - slot 32): vật phẩm LIME_DYE, tên "Xác Nhận Gửi Loa", lore hiển thị bản xem trước {message} và thông báo trừ {cost} Cổ Thạch khi bấm xác nhận.
- Nút đóng menu (close - slot 35): vật phẩm BARRIER, tên "Đóng Giao Diện", lore thông báo hủy bản nháp và không trừ Cổ Thạch.
- Dữ liệu thực tế trong world-speaker.json: pending đang rỗng ([]), history có 4 bản ghi gồm NedaHirofumi2 ("dasdasdasda", time 1794836237266), NedaHirofumi ("con di me may", time 1794838209677), NedaHirofumi ("dasdasdasd", time 1794841484230), YinKenna ("yeu kurumi vai o", time 1796472395936).

## 6. Liên Kết Hệ Sinh Thái Plugin
- Nexo: cung cấp các glyph tùy chỉnh trong plugins/Nexo/glyphs/nexo_defaults/icon.yml gồm full_head_broadcast_quest, line_broadcast, first_head_broadcast, cothach_icon, cùng các glyph giao diện tt_gui_info, tt_gui_confirm, tt_gui_cancel, click_icon và lệnh dịch chuyển khung <shift:-2>.
- TurtleTop (plugins/TurtleTop/points.yml): sử dụng lệnh turtlebroadcast:broadcast để phát tin tổng kết Top Điểm Boss, Top Luyện Khí tuần, Top Luyện Đan tuần, Top Nạp Thẻ tháng, Top Linh Khí tuần, KOTH Top Phong Thần, Nguyệt Hội và Trung Thu.
- ajLeaderboards (plugins/ajLeaderboards/config.yml): sử dụng turtlebroadcast:broadcast để thông báo tổng kết Top 20 tuần của sự kiện Nguyệt Lộ.
- TuTienLevel (plugins/TuTienLevel/config.yml): bật use-turtlebroadcast-format: true để đồng bộ khung thông báo khi người chơi lên cấp (level-up-notify).
- TuTienCore (plugins/TuTienCore/rankup.yml): bật use-turtlebroadcast-format: true để đồng bộ thông báo khi người chơi nâng rank (/rank).
- CommandHider (plugins/CommandHider/config.yml): đưa loathegioi vào danh sách lệnh được phép gọi.
- PlayerPoints (suy luận từ ShopGUIPlus/TAB dùng %playerpoints_points% cho Cổ Thạch): đơn vị tiền tệ thu phí khi người chơi xác nhận gửi Loa Thế Giới trong gui.yml là Cổ Thạch.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu bộ lọc từ ngữ và chống spam trong cấu hình Loa Thế Giới: dữ liệu world-speaker.json ghi nhận người chơi NedaHirofumi đã gửi nội dung thô tục ("con di me may") và các chuỗi test vô nghĩa ("dasdasdasda", "dasdasdasd") lên kênh toàn server. Trong config.yml và gui.yml không có mục cấu hình black-list từ cấm, cooldown giữa các lần gửi hay độ dài tối thiểu/tối đa của nội dung.
- Lỗi thụt lề YAML ở cuối mục broadcasts.tips (config.yml dòng 130-133): khối sound (minecraft:entity.experience_orb.pickup, volume 0.8, pitch 1.4) bị thụt lề nằm lọt vào bên trong phần tử cuối cùng của danh sách messages thay vì nằm ngang hàng với key messages. Cần kiểm tra lại vì mục tips đã có một khối sound khác ở dòng 66-71.
- Mục broadcasts.events đang tắt và chưa được địa phương hóa: còn giữ nguyên nội dung tiếng Anh mặc định ("New event starts soon. Check /events for details.") và lệnh /events không khớp với ngôn ngữ Tiếng Việt của toàn server.
- Cấu hình chi phí, thời gian hiển thị và hàng đợi của Loa Thế Giới không có trong config: chú thích trong gui.yml ghi rõ "Prices/timers here are display placeholders, not gameplay settings", tức giá Cổ Thạch và thời gian hiển thị thực tế có thể bị hardcode trong JAR hoặc đặt ở plugin khác, gây khó khăn cho việc điều chỉnh nhanh qua YAML.
- Lỗi định dạng dòng tip trong config.yml dòng 107-108: lệnh "/tiendao panel" bị ngắt thành 2 dòng riêng biệt ('... &7(/tiendao' và '&7 panel)'), dễ làm vỡ liên kết hiển thị hoặc khiến người chơi hiểu nhầm cú pháp lệnh.
- Lỗi trích xuất metadata file JAR: bộ audit không đọc được plugin.yml trong TurtleBroadcast-1.0-SNAPSHOT.jar do lỗi "unpack requires a buffer of 32 bytes" (có thể do file JAR bị nén/obfuscate hoặc định dạng zip bất thường), cần kiểm tra trực tiếp mã nguồn/JAR nếu muốn rà soát quyền hạn và logic trừ Cổ Thạch phía server.
