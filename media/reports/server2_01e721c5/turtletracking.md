# Kênh Báo Cáo Plugin: TurtleTracking (server2_01e721c5)

- **Mã kênh (Unit ID)**: `turtletracking`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `TurtleTracking.jar`
- **Nhóm chức năng**: Phân tích / Theo dõi chỉ số server (Server Analytics & Online Tracking)
- **Trạng thái**: Đang hoạt động với cấu hình tối giản (chỉ gồm 1 file config.yml, thông tin descriptor trong JAR không trích xuất được do lỗi đọc file nén).

## 1. Vai Trò & Tóm Tắt
Plugin nội bộ (thuộc bộ Turtle) chuyên theo dõi và lấy mẫu chỉ số người chơi online trên cụm server định danh "tiendao", đẩy dữ liệu về database dùng chung và tự động loại trừ bot TurtleClone.

## 2. Dùng Cho Việc Gì Trong Gameplay
TurtleTracking là plugin hạ tầng phía máy chủ, không trực tiếp tạo tính năng tương tác cho người chơi trong gameplay (không có vật phẩm, rương, menu, shop, thế giới hay quái vật riêng). Vai trò thực tế của plugin này là theo dõi lưu lượng người chơi trực tuyến và ghi nhận số liệu hoạt động của máy chủ "tiendao" về hệ thống cơ sở dữ liệu dùng chung cho quản trị viên, đồng thời loại trừ các bot TurtleClone để thống kê chính xác lượng người chơi thật.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Định danh logic của máy chủ trong hệ thống đa cụm: server-id được đặt là "tiendao", dùng để phân biệt dữ liệu của server TuTien Skyblock này với các cụm server khác khi ghi về cùng một cơ sở dữ liệu.
- Chu kỳ đẩy dữ liệu theo dõi (tracking.flush-interval-ticks: 1200): lưu hoặc đẩy dữ liệu thống kê định kỳ mỗi 1200 ticks (tương đương 60 giây nếu server chạy chuẩn 20 TPS).
- Chu kỳ lấy mẫu người chơi trực tuyến (tracking.online-sample-interval-ticks: 1200): ghi nhận mẫu số lượng người chơi online định kỳ mỗi 1200 ticks (60 giây một lần).
- Bộ lọc bot và kết nối database dùng chung (hard-code): theo chú thích trong config.yml, cấu hình kết nối cơ sở dữ liệu dùng chung và logic bỏ qua bot TurtleClone đã được gán cứng trực tiếp bên trong file JAR thay vì khai báo ra file YAML.

## 4. Lệnh & Quyền Chính
- Không đọc được danh sách lệnh và quyền (permissions_count: 0, commands: {}) do quá trình trích xuất descriptor từ TurtleTracking.jar bị lỗi "unpack requires a buffer of 32 bytes". Trong thư mục cấu hình cũng không có file language hay file khai báo lệnh nào khác.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương, tỷ lệ rơi/mở, menu GUI, cửa hàng (shop), thế giới (world) hay quái vật (mob) nào được định nghĩa trong dữ liệu của TurtleTracking. Thư mục plugins/TurtleTracking chỉ chứa duy nhất 1 file là config.yml (644 bytes).

## 6. Liên Kết Hệ Sinh Thái Plugin
- TurtleClone / LeDatClone-Backend: chú thích trong plugins/TurtleTracking/config.yml xác nhận plugin có cơ chế bỏ qua bot TurtleClone khi thống kê. Trên snapshot server2_01e721c5 có tồn tại plugin LeDatClone-Backend (trong plugins/LeDatClone-Backend/config/disguise.yml có đề cập lệnh /ledatclone và /turtleclone), giúp số liệu online thực tế không bị nhiễu bởi các clone/bot treo trên server.
- Không ghi nhận file cấu hình của plugin nào khác trong snapshot server2_01e721c5 tham chiếu trực tiếp tới TurtleTracking qua PlaceholderAPI hay YAML.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Hard-code thông tin database và logic nghiệp vụ: chú thích trong config.yml cho thấy thông tin kết nối database dùng chung và bộ lọc bot TurtleClone bị gán cứng trong TurtleTracking.jar (kích thước 5.468.954 bytes, khá lớn đối với một plugin chỉ lấy mẫu online, nhiều khả năng đóng gói kèm thư viện driver SQL/HikariCP hoặc thư viện mạng). Khi đổi máy chủ database, đổi mật khẩu hoặc đổi tên hệ thống bot, quản trị viên không thể sửa qua config mà buộc phải biên dịch lại JAR.
- Rủi ro bảo mật và quy trình Clean-Room: vì thông tin kết nối cơ sở dữ liệu được gán cứng trong mã nguồn JAR, cần kiểm tra hoặc loại bỏ hoàn toàn trước khi tái sử dụng hoặc đóng gói lại; đồng thời tên gọi TurtleTracking và logic gán cứng TurtleClone cần được thay thế nếu chuẩn hóa sang hệ thống mới.
- Lỗi đọc metadata JAR khi audit: jar_descriptor trả về lỗi "unpack requires a buffer of 32 bytes" (thường do file JAR bị nén/obfuscate bất thường hoặc cấu trúc ZIP header không tương thích với script trích xuất), khiến không xác định được phiên bản, tác giả, danh sách depend/softdepend hay lệnh đăng ký bên trong plugin.yml/paper-plugin.yml.
- Thiếu kiểm soát định danh trùng lặp và khả năng giám sát: config.yml khuyến cáo server-id phải đặt khác nhau cho mỗi server; nếu nhân bản bản sao server "tiendao" sang node khác mà quên đổi server-id, dữ liệu thống kê trong database dùng chung sẽ bị ghi đè hoặc cộng dồn sai lệch. Chu kỳ 1200 ticks (60 giây) là mức nhẹ cho hiệu năng, tuy nhiên không có tùy chọn log debug hay cấu hình pool/timeout trong config để xử lý sự cố khi database dùng chung bị nghẽn mạng.
