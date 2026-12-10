# Kênh Báo Cáo Plugin: TurtleClearTrash (server2_01e721c5)

- **Mã kênh (Unit ID)**: `turtlecleartrash`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `TurtleClearTrash.jar`
- **Nhóm chức năng**: Tối ưu hiệu năng và Dọn vật phẩm rơi (Entity Cleanup)
- **Trạng thái**: Đang bật (enabled: true), cấu hình tối giản với 1 tệp config.yml, chưa đọc được metadata descriptor từ tệp TurtleClearTrash.jar.

## 1. Vai Trò & Tóm Tắt
Plugin dọn vật phẩm rơi nhẹ (ClearTrash) tự động theo chu kỳ 300 giây, chia tải theo tick để tối ưu hiệu năng cho server TuTien Skyblock Purpur 1.21.11, hiện đang bật và chạy với 1 tệp cấu hình tiếng Việt duy nhất tại plugins/TurtleClearTrash/config.yml.

## 2. Dùng Cho Việc Gì Trong Gameplay
TurtleClearTrash là plugin nội bộ siêu nhẹ (tệp JAR chỉ 8.996 bytes) chuyên xử lý dọn dẹp các thực thể vật phẩm rơi (Item) trên mặt đất nhằm giảm tải CPU và hạn chế tụ đọng thực thể tại các đảo Skyblock hoặc khu vực farm trên server Purpur 1.21.11. Khác với các plugin dọn dẹp đa năng thường xóa cả quái vật hay xe mỏ, plugin này chỉ nhắm vào vật phẩm rơi trong các chunk đang tải, chừa lại đồ mới rơi trong 30 giây và rải việc quét, xóa qua nhiều tick để không gây tụt TPS đột ngột.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Kích hoạt tự động dọn rác: enabled: true, chu kỳ dọn mỗi 300 giây (interval-seconds: 300, tương đương 5 phút một lần).
- Cảnh báo trước khi dọn: warning-seconds: [10, 5], gửi thông báo nhắc người chơi nhặt đồ trước 10 giây và 5 giây.
- Ngưỡng tuổi vật phẩm tối thiểu: minimum-age-seconds: 30, giữ lại các vật phẩm vừa rơi trên đất dưới 30 giây để tránh xóa nhầm đồ người chơi vừa làm rơi hoặc vừa đào ra.
- Phân bổ tải chống giật lag theo từng tick: xử lý tối đa 8 chunk mỗi tick (chunks-per-tick: 8), kiểm tra tối đa 500 thực thể mỗi tick (entities-per-tick: 500) và xóa tối đa 100 chồng vật phẩm mỗi tick (removals-per-tick: 100). Chỉ quét thực thể Item nằm trong các chunk đang được tải.
- Cơ chế miễn trừ mặc định theo chú thích cấu hình: luôn giữ lại Item có trạng thái unlimited lifetime, Item mang PDC turtlecleartrash:protect hoặc scoreboard tag turtlecleartrash.protect, đồng thời không xóa mob, NPC hay thực thể display.
- Bản địa hóa thông báo: toàn bộ 6 chuỗi thông báo (warning, complete, reloaded, busy, denied, usage) sử dụng tiếng Việt có dấu với tiền tố [Dọn Rác] và mã màu dấu &, hỗ trợ placeholder {seconds}, {stacks}, {items}, {label}.

## 4. Lệnh & Quyền Chính
- Lệnh suy luận từ messages.usage trong plugins/TurtleClearTrash/config.yml: hỗ trợ /{label} now (chạy dọn vật phẩm ngay) và /{label} reload (tải lại tệp config.yml).
- Thông báo phản hồi lệnh hiện có: messages.reloaded (tải lại thành công), messages.busy (đang trong quá trình dọn), messages.denied (thiếu quyền sử dụng).
- Khoảng trống dữ liệu lệnh và quyền: tên lệnh chính thức ({label}), danh sách alias và tên permission node cụ thể chưa xác định được do tệp plugins/TurtleClearTrash.jar gặp lỗi đọc descriptor ("unpack requires a buffer of 32 bytes"), khiến các trường descriptor_type, commands và permissions_count đều trả về null hoặc 0.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu GUI, rương (crates), shop, bảng tỷ lệ, quái tùy chỉnh: không có trong dữ liệu của TurtleClearTrash. Plugin chỉ cấu hình bằng 1 tệp YAML duy nhất là plugins/TurtleClearTrash/config.yml (997 bytes).
- Danh sách thế giới loại trừ (excluded-worlds): đang để trống ([]), nghĩa là áp dụng cơ chế dọn cho tất cả các thế giới trên server nếu chunk đang được tải.
- Danh sách vật phẩm bảo vệ theo Material (protected-materials): đang để trống ([]). Trong chú thích config.yml có ghi nhận ví dụ cú pháp là [DIAMOND, NETHERITE_SWORD], nhưng hiện tại quản trị viên chưa thêm bất kỳ Material nào vào danh sách bảo vệ.
- Khóa bảo vệ thực thể được ghi nhận trong chú thích: PDC turtlecleartrash:protect, scoreboard tag turtlecleartrash.protect, và thuộc tính unlimited lifetime.

## 6. Liên Kết Hệ Sinh Thái Plugin
- SuperiorSkyblock2 và gameplay Skyblock: dọn vật phẩm rơi dư thừa từ farm đảo, máy farm hoặc người chơi vứt đồ trên các chunk đảo đang tải mà không làm mất mob farm hay NPC/Display trên đảo.
- Hệ sinh thái TuTien, Turtle và Rozen (suy luận từ cấu hình bảo vệ): các plugin khác hoặc lệnh/kịch bản trên server có thể gắn PDC turtlecleartrash:protect, scoreboard tag turtlecleartrash.protect hoặc đặt unlimited lifetime cho các vật phẩm sự kiện, đồ Tu Tiên hoặc vật phẩm trang trí để tránh bị dọn nhầm. Không ghi nhận tệp cấu hình phụ thuộc trực tiếp (depend/softdepend đều rỗng do lỗi đọc JAR).

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi trích xuất descriptor JAR: công cụ audit báo lỗi "unpack requires a buffer of 32 bytes" với plugins/TurtleClearTrash.jar (kích thước 8.996 bytes). Cần kiểm tra trực tiếp tệp JAR trên máy chủ gốc (xem plugin.yml hoặc paper-plugin.yml bên trong) để xác minh tên lệnh chính xác thay cho {label}, tên permission node, phiên bản hỗ trợ Purpur/Folia 1.21.11 và xem JAR có bị hỏng hoặc đóng gói khác chuẩn zip thông thường hay không.
- Rủi ro mất vật phẩm giá trị do protected-materials đang trống ([]): nếu người chơi lỡ vứt hoặc chết rơi đồ quý (ví dụ vật phẩm Tu Tiên, công cụ, nguyên liệu hiếm) quá 30 giây mà đồ đó không được plugin nguồn gắn sẵn PDC turtlecleartrash:protect hoặc scoreboard tag turtlecleartrash.protect, đồ sẽ bị xóa sau chu kỳ 300 giây. Nên rà soát và bổ sung các Material quan trọng hoặc xác nhận các plugin TuTien/Rozen có gắn tag bảo vệ tương thích hay không.
- Rủi ro dọn tại khu vực spawn hoặc sảnh giao dịch do excluded-worlds đang trống ([]): nếu server có thế giới đặc biệt dùng cơ chế thả vật phẩm rơi trang trí mà không bật unlimited lifetime hoặc tag bảo vệ, vật phẩm đó có thể bị xóa khi có người chơi tải chunk. Nên cân nhắc đưa các thế giới không cần dọn vào excluded-worlds nếu cần.
- Ngưỡng giới hạn tick an toàn nhưng cần theo dõi khi quá tải cục bộ: mức 8 chunk/tick, 500 thực thể/tick và 100 lần xóa/tick khá hợp lý cho Purpur, tuy nhiên nếu nhiều đảo farm tạo hàng chục nghìn chồng vật phẩm cùng lúc, một lần quét có thể kéo dài qua nhiều tick và kích hoạt thông báo busy nếu gọi lệnh thủ công ngay lúc đó.
- Chính sách chuỗi văn bản và thương hiệu: tệp config.yml hiện dùng tiếng Việt hoàn toàn và không chứa ký tự hay thông tin nhạy cảm, mật khẩu, token. Nếu có kế hoạch chuẩn hóa sang hệ sinh thái OmniSMP sạch tiếng Việt theo quy chuẩn riêng về sau, cần đổi tên plugin, gói mã nguồn và bản địa hóa lại tệp config.yml.
