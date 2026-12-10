# Kênh Báo Cáo Plugin: CMDCooldowns (server2_01e721c5)

- **Mã kênh (Unit ID)**: `cmdcooldowns`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `CMDCooldowns.jar`
- **Nhóm chức năng**: Quản trị lệnh, chống spam và duyệt lệnh qua Discord
- **Trạng thái**: Hoạt động đầy đủ cả 3 phân hệ trong config.yml (command cooldown, duyệt lệnh Discord /sadmin và báo cáo Spark TPS); có dữ liệu vận hành thực tế với 111 bản ghi yêu cầu trong requests.yml.

## 1. Vai Trò & Tóm Tắt
CMDCooldowns là plugin tùy chỉnh nội bộ (tác giả DragonDirt, file JAR nặng 11.45 MB nhưng không đọc được descriptor do lỗi unpack buffer 32 bytes) thực hiện hai nhiệm vụ: kiểm soát cooldown chống spam lệnh cho người chơi và làm cầu nối duyệt lệnh console (/sadmin) kèm báo cáo TPS Spark lên Discord cho đội ngũ quản trị.

## 2. Dùng Cho Việc Gì Trong Gameplay
Plugin nội bộ (tác giả ghi nhận trong config.yml là DragonDirt) đóng vai trò kép trên server TuTien Skyblock: (1) hạn chế người chơi spam các lệnh cơ bản như kit, home, spawn, tpa, rtp nhằm giảm tải hệ thống dịch chuyển và nhận quà; (2) cung cấp quy trình kiểm soát nội bộ cho đội ngũ staff (cụ thể trong log chỉ có ZerefJanuary và DragonDirt gửi yêu cầu, DragonDirt phê duyệt trên Discord) khi cần cấp tu vi, chỉnh cảnh giới, phát points, tặng pet, vật phẩm luyện khí hay gói VIP mà không cần cấp quyền console trực tiếp trong game, đồng thời giám sát hiệu năng TPS qua Discord.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Cơ chế chống spam và giới hạn thời gian cho lệnh (command cooldown): bật (enabled: true), cooldown mặc định 3.0 giây cho mọi lệnh không có mục riêng, so sánh theo lệnh gốc (match-with-args: false).
- Cooldown riêng từng lệnh trong command-cooldowns: kit (5.0 giây), home (3.0 giây), spawn (10.0 giây), tpa (10.0 giây), rtp (60.0 giây), help (0 giây - không giới hạn).
- Thông báo khi dính cooldown (messages.on-cooldown): "&cVui long cho &e%time%s &ctruoc khi dung lenh tiep theo." (tiếng Việt không dấu, hỗ trợ placeholder %time% và mã màu dấu &).
- Tính năng duyệt lệnh console qua Discord Bot (discord.enabled: true): sử dụng Bot Token đã được ẩn, gửi yêu cầu từ /sadmin lên kênh ID 1526876389322788864 kèm 2 nút Duyệt và Từ chối; lịch sử 111 yêu cầu được lưu bền vững trong requests.yml (103 SUCCESS, 4 REJECTED, 4 PENDING).
- Báo cáo TPS tự động từ Spark sang Discord (discord.tps-report): bật (enabled: true), gửi kết quả "spark tps" định kỳ mỗi 120 giây vào kênh Discord ID 1528646277901058098.

## 4. Lệnh & Quyền Chính
- /sadmin <lenh> - Gửi yêu cầu thực thi lệnh console lên kênh Discord để admin duyệt qua nút bấm Duyệt hoặc Từ chối (quyền yêu cầu theo chú thích config: cmdcooldowns.send.cmd).
- /sadmin check - Xem lịch sử và trạng thái các yêu cầu duyệt lệnh lưu trong requests.yml.
- Quyền bỏ qua cooldown được cấu hình: cmdcooldowns.bypass (bypass-permission trong config.yml).
- Lưu ý dữ liệu JAR: không đọc được danh sách lệnh và quyền đầy đủ trong plugin.yml vì jar_descriptor báo lỗi unpack requires a buffer of 32 bytes.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có cấu hình menu GUI, shop, thế giới hay quái vật trong thư mục CMDCooldowns.jar / plugins/CMDCooldowns (chỉ có 2 tệp config.yml và requests.yml).
- Các vật phẩm, gói quà và cấp bậc được nhắc tới gián tiếp qua các lệnh đã duyệt trong requests.yml gồm: vật phẩm thiencapluyenkhilo-tier1 (lệnh lk give), pet hạng ss và sss (lệnh pet give KDawn/mikuuoki04), gói vip5 và vip6 (lệnh cr give NeyuQ40999), các mốc cảnh giới SO_KY, HAU_KY, DINH_PHONG, VIEN_MAN (lệnh canhgioi set), và đơn vị tu vi / tutien / points.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Spark: tích hợp gián tiếp qua tác vụ định kỳ 120 giây thu thập và gửi kết quả lệnh "spark tps" lên Discord.
- Hệ thống TuTien / TuVi / CanhGioi / LuyenKhi (lk): được vận hành gián tiếp thông qua 88 yêu cầu duyệt lệnh console trong requests.yml gồm tuvi (71 lần), canhgioi (15 lần), tutien (1 lần), lk (1 lần).
- PlayerPoints (points): 13 yêu cầu cấp điểm qua lệnh points give (ví dụ 158, 250, 500, 2000 điểm).
- Plugin quà tặng / rương / gói rank (cr) và Thú cưng (pet): 4 yêu cầu lệnh cr give (các gói vip5, vip6) và 3 yêu cầu lệnh pet give (hạng ss và sss).
- Các lệnh cơ bản trên server (Essentials/Spawn/RTP/Kit): được điều tiết cooldown gồm kit, home, spawn, tpa, rtp, help.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu dữ liệu descriptor của JAR: jar_descriptor gặp lỗi "unpack requires a buffer of 32 bytes" nên không xác minh được phiên bản plugin, main class, danh sách lệnh/quyền khai báo trong plugin.yml, hoặc khả năng tương thích Folia/async từ bytecode.
- Kích thước JAR lớn bất thường (11,451,741 bytes - khoảng 11.45 MB) cho thấy nhiều khả năng plugin đóng gói kèm thư viện Discord Bot (như JDA) bên trong JAR; cần kiểm tra định kỳ lượng bộ nhớ và luồng mạng khi kết nối Discord Gateway trên Purpur 1.21.11.
- Lệch giữa chú thích và giá trị cấu hình: mục command-cooldowns ghi chú thích "# /tpa moi 30 giay" nhưng giá trị thực tế đang đặt là 10.0 giây.
- Rủi ro bảo mật và quy trình duyệt lệnh: requests.yml lưu lịch sử 111 lệnh nhạy cảm (như tuvi set tới 13,000,000,000, canhgioi set, points give, cr give, pet give, lk give) và chỉ dựa vào một quyền cmdcooldowns.send.cmd cùng một người duyệt duy nhất (dragondirt). Ngoài ra có 4 yêu cầu đang kẹt ở trạng thái PENDING (trong đó có lệnh sai cú pháp "check\\", "points give zerefjanuary" thiếu tham số) và 2 lệnh gõ nhầm tham số "cr give to NeyuQ40999 vip5/vip6" vẫn được đánh dấu SUCCESS.
- Vấn đề bản địa hóa và chuỗi cấu hình: thông báo on-cooldown đang để tiếng Việt không dấu ("&cVui long cho &e%time%s &ctruoc khi dung lenh tiep theo.") và có lệ thuộc hệ thống mã màu ký tự & kiểu cũ. Nếu quy hoạch theo hướng OmniSMP chuẩn hóa, cần tách riêng phần cooldown ra khỏi chức năng Discord bot /sadmin, loại bỏ chuỗi tiếng Việt và mã hóa cứng, đồng thời bổ sung kiểm tra cú pháp / whitelist lệnh trước khi chạy console.
