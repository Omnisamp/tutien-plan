# Kênh Báo Cáo Plugin: AxKoth (server2_01e721c5)

- **Mã kênh (Unit ID)**: `axkoth`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: PvP - Sự kiện tranh đoạt vùng (KOTH - King of the Hill)
- **Trạng thái**: Đã cấu hình và sử dụng thực tế (chỉ có dữ liệu thư mục plugin_dir_only gồm 4 file YAML và 1 file .db, không có file JAR trong snapshot).

## 1. Vai Trò & Tóm Tắt
AxKoth là plugin tổ chức sự kiện tranh đoạt khu vực PvP (King of the Hill), được Việt hóa thành sự kiện Tông Môn Đại Chiến nhằm tạo sân chơi giao tranh định kỳ và đua top KOTH trên server TuTien Skyblock.

## 2. Dùng Cho Việc Gì Trong Gameplay
AxKoth tổ chức sự kiện tranh đoạt vùng chiến thuật PvP mang tên Tông Môn Đại Chiến tại khu vực Spawn của server TuTien Skyblock. Người chơi tham gia giao tranh trong khu vực quy định, cố gắng đứng vững trong 60 giây liên tục mà không bị đánh bật ra để đoạt chiến kỳ. Người chiến thắng được cộng điểm xếp hạng KOTH trên TurtleTop và nhận 30 Points, tạo động lực cạnh tranh PvP định kỳ theo khung giờ hàng ngày hoặc kích hoạt thủ công bằng vật phẩm lệnh bài.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Tên hiển thị sự kiện: Tông Môn Đại Chiến (Việt hóa toàn bộ messages.yml theo văn phong Tu Tiên như tu sĩ, chiến địa tông môn, dựng chiến kỳ, lệnh bài khai chiến).
- Chiến địa hoạt động duy nhất: PvP (file koths/PvP.yml), chế độ CAPTURE (giữ vùng liên tục). Thời gian chiếm giữ yêu cầu: 60 giây (capture-time-seconds: 60). Nếu rời vùng hoặc bị đánh bật ra sẽ reset bộ đếm (capture-end-reset-time: true). Thời gian chạy tối đa mỗi trận: 7200 giây, tức 2 giờ (max-time-seconds: 7200). Nếu hết giờ mà chưa có người chiếm xong thì không trao thưởng cho người đang giữ (end-reward-capturer: false). Số người chơi tối thiểu để mở: 0 (minimum-players: 0).
- Lịch tự động trong schedulers.yml (pvp-daily, timezone: server, random: false): tự động mở chiến địa PvP theo CRON vào 4 khung giờ hàng ngày là 09:00 (0 9 * * *), 12:00 (0 12 * * *), 16:00 (0 16 * * *) và 20:00 (0 20 * * *).
- Hiển thị thông báo và cập nhật UI (config.yml): định dạng thời gian timer-format: 1 (HH:MM:SS), nhắc tiến độ chiếm trên chat mỗi 5 giây (capture-broadcast-every-seconds: 5) với phạm vi toàn server (broadcast-distance: 0), cập nhật bảng xếp hạng bất đồng bộ mỗi 180 giây, cập nhật Bossbar và Scoreboard mỗi 10 ticks (0.5 giây). Hiệu ứng phát sáng người đang chiếm (capturer-glow) đang tắt.
- Bảo vệ chống gian lận khi chiếm: chặn chiếm khi không ở chế độ Sinh tồn (gamemode) và chặn khi đang ẩn thân (vanish) qua thông báo actionbar trong messages.yml.
- Cơ sở dữ liệu lưu trữ: sử dụng H2 cục bộ (database.type: h2), có file .db trong thư mục plugin. Phần cấu hình MySQL chỉ để giá trị mẫu mặc định và không được kích hoạt.

## 4. Lệnh & Quyền Chính
- Lệnh gốc và bí danh trong config.yml: /axkoth, /koth.
- Các lệnh con được liệt kê trong messages.yml: /axkoth wand (nhận pháp khí định giới), /axkoth create <KOTH> <CAPTURE/SCORE> (lập chiến địa), /axkoth delete <KOTH> (xóa chiến địa), /axkoth start <KOTH> (khai mở đại chiến), /axkoth stop <KOTH> (kết thúc đại chiến), /axkoth stopall (dừng toàn bộ chiến địa), /axkoth editor <KOTH> (mở giao diện GUI chỉnh sửa chiến địa), /axkoth schedulers (mở lịch khai chiến), /axkoth tp <KOTH> (dịch chuyển tới trung tâm chiến địa), /axkoth list (xem danh sách chiến địa), /axkoth givestarter <KOTH> <player> [amount] (trao lệnh bài khai chiến), /axkoth reload (tải lại cấu hình), /axkoth resetwins <player> (xóa chiến tích người chơi).
- Quyền hạn ghi nhận trong config.yml: quyền nhận thông báo cập nhật khi vào game dạng <plugin-name>.update-notify (tức axkoth.update-notify). Danh sách permission chi tiết khác không có trong snapshot do thiếu file JAR và plugin.yml.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm công cụ quản trị (selection-wand trong messages.yml): Rìu Vàng (GOLDEN_AXE) tên PHÁP KHÍ ĐỊNH GIỚI, chuột trái chọn ranh giới thứ nhất, chuột phải chọn ranh giới thứ hai.
- Vật phẩm triệu hồi sự kiện (starter trong koths/PvP.yml): Bột Quỷ Lửa (BLAZE_POWDER) có hiệu ứng phát sáng (glow: true), tên hiển thị PvP Koth Starter, lore tiếng Anh gồm các dòng Information, Location, Time, Max Time và hướng dẫn bấm để mở sự kiện (đang tắt Việt hóa ở file này). Được cấp bằng lệnh /axkoth givestarter.
- Khu vực chiến địa PvP (zone trong koths/PvP.yml): đặt tại thế giới spawn, tọa độ location1 là X 10329, Y 80, Z 9675 và location2 là X 10315, Y 92, Z 9661 (kích thước hộp 15 x 13 x 15 block). Không có quái vật, rương hay shop riêng trong cấu hình AxKoth.
- Phần thưởng vật phẩm (reward-items): đã bị comment (tắt) trong koths/PvP.yml (phần thưởng mẫu gốc gồm 1 diamond và 3 iron_ingot), chỉ sử dụng reward-commands (turtletop add %player% koth 1 và points give %player% 30). Các mục start-commands, end-commands, capture-start-commands, capture-end-commands đều để trống.
- Hologram tại chiến địa (koths/PvP.yml): đang bật (enabled: true), độ lệch vị trí x: 0, y: 1.5, z: 0, căn giữa, billboard vertical, nền trong suốt (00000000), có bóng chữ. Hiển thị 8 dòng thông tin gồm tiêu đề TÔNG MÔN ĐẠI CHIẾN, tên chiến địa, người đang chiếm và thời gian còn lại, thời gian chiếm giữ, tọa độ, phần thưởng (+1 điểm KOTH và 30 Points), giờ mở hàng ngày (đang ghi 12:00 - 14:00 - 18:00 - 20:00) và hướng dẫn đứng trong vùng.
- Bossbar và Scoreboard (koths/PvP.yml): Bossbar đang bật, chỉ hiện khi có người đang chiếm (only-show-when-capturing: true), tầm nhìn 64 block, màu RED, kiểu NOTCHED_20. Scoreboard đang tắt (enabled: false) và vẫn giữ dòng IP mặc định play.yourserver.com.
- Menu giao diện GUI: có lệnh mở trình chỉnh sửa GUI nội bộ qua /axkoth editor <KOTH> và /axkoth schedulers (lưu ý trong messages.yml nhắc quản trị viên phải chạy /axkoth reload sau khi đóng trình chỉnh sửa). Không có file YAML menu riêng trong thư mục AxKoth.

## 6. Liên Kết Hệ Sinh Thái Plugin
- TurtleTop: thực thi lệnh thưởng turtletop add %player% koth 1 để cộng 1 điểm KOTH vào bảng xếp hạng cho người chiếm thành công.
- Hệ thống Points (PlayerPoints hoặc plugin quản lý điểm tương ứng): thực thi lệnh thưởng points give %player% 30 cho người thắng cuộc.
- BattlePass, GSit, DeluxeCombat: đều được bật đăng ký hook trong config.yml (register: true) nhằm đồng bộ nhiệm vụ BattlePass, ngăn ngồi (GSit) và gắn trạng thái giao tranh PvP (DeluxeCombat).
- SuperiorSkyblock2: được liệt kê trong danh sách hỗ trợ của AxKoth nhưng đang để hooks.team-plugin: none, tức là chưa liên kết hệ thống đảo/tông môn với KOTH.
- Discord Webhook (koths/PvP.yml): cả 5 sự kiện start, stop, capture-start, capture-end, captured đều đang bật enabled: true nhưng trường url để trống nên không gửi tin nhắn ra Discord.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Mâu thuẫn giờ mở sự kiện giữa lịch CRON và Hologram: file schedulers.yml cấu hình mở vào 09:00, 12:00, 16:00, 20:00 hàng ngày, nhưng dòng hiển thị trên Hologram trong koths/PvP.yml lại ghi 12:00, 14:00, 18:00, 20:00. Cần đồng bộ lại để tránh người chơi chờ nhầm giờ.
- Chưa liên kết team-plugin với SuperiorSkyblock2: dù server chạy SuperiorSkyblock2 và sự kiện đặt tên là Tông Môn Đại Chiến (nội dung messages.yml cũng nhắc đến tông môn thắng cuộc), mục hooks.team-plugin trong config.yml vẫn để none. Hệ quả là chiếm KOTH tính theo cá nhân, hai thành viên cùng đảo có thể giành hoặc làm mất lượt của nhau.
- Việt hóa chưa đồng bộ ở koths/PvP.yml: vật phẩm Koth Starter (BLAZE_POWDER) vẫn để tên và lore tiếng Anh, các embed Discord Webhook cũng để tiếng Anh (Get ready!, CAPTURED), và phần Scoreboard (dù đang tắt) vẫn còn dòng play.yourserver.com.
- Discord Webhook bật nhưng thiếu URL: cả 5 sự kiện webhook đều enabled: true nhưng url rỗng, nếu plugin vẫn xử lý tạo payload mỗi khi có sự kiện thì thừa tác vụ hoặc gây log cảnh báo không cần thiết. Nên tắt enabled: false nếu chưa dùng hoặc điền URL kênh thông báo.
- Thiếu tính năng hỗ trợ quan sát người giữ: capturer-glow đang tắt (false) và bossbar chỉ hiện trong 64 block khi có người chiếm, trong khi vùng KOTH chỉ rộng 15x15. Nếu giao tranh đông người, bật capturer-glow sẽ giúp xác định mục tiêu rõ hơn.
- Giới hạn phạm vi kiểm tra: snapshot là dạng plugin_dir_only (không có JAR và plugin.yml) và file cơ sở dữ liệu .db bị bỏ qua khi trích xuất văn bản, do đó chưa xác minh được phiên bản JAR cụ thể trên Purpur 1.21.11, khả năng tương thích Folia hay lịch sử thắng cuộc trong database.
