# Kênh Báo Cáo Plugin: BungeeGuard (server1_7943d656)

- **Mã kênh (Unit ID)**: `bungeeguard`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `BungeeGuard.jar`
- **Nhóm chức năng**: Bảo mật hạ tầng Proxy và Xác thực Kết nối Backend (Proxy Security / Handshake Authentication)
- **Trạng thái**: Đang hoạt động với cấu hình cơ bản (1 token trong allowed-tokens, verbose đang bật), nhưng phát hiện các rủi ro bảo mật và vận hành cần khắc phục ngay (token yếu, lỗi đọc metadata JAR, bind 0.0.0.0, verbose bật trên production).

## 1. Vai Trò & Tóm Tắt
Plugin bảo mật tầng kết nối (BungeeGuard+, file BungeeGuard.jar dung lượng 37357 bytes) chịu trách nhiệm xác thực token bí mật trong gói tin chuyển tiếp (BungeeCord forwarding) từ Proxy trước khi cho phép người chơi vào máy chủ backend Purpur 1.21.11 (server1_7943d656).

## 2. Dùng Cho Việc Gì Trong Gameplay
BungeeGuard là plugin bảo mật hạ tầng mạng, không trực tiếp tạo ra tính năng gameplay Tu Tiên hay MMORPG (không có tu vi, linh khí, phụ bản hay vật phẩm). Tuy nhiên, nó đóng vai trò nền tảng sống còn cho toàn bộ gameplay của server server1_7943d656: do server backend chạy ở chế độ online-mode=false và bungeecord=true để nhận người chơi từ Proxy, nếu không có BungeeGuard kiểm tra token xác thực trong gói tin handshake, bất kỳ ai cũng có thể tự tạo proxy giả mạo kết nối thẳng vào cổng 30021, lấy danh tính UUID của Admin hoặc top cao thủ Tu Tiên để chiếm quyền OP, cướp đồ MMOItems, phá hủy kinh tế và dữ liệu bang hội.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Danh sách token hợp lệ (allowed-tokens): Cấu hình 1 token xác thực được phép trong plugins/BungeeGuard/config.yml (độ dài 12 ký tự chữ và số, giá trị được ẩn để bảo mật). Token này được dùng để đối chiếu với dữ liệu mà proxy gửi kèm trong gói tin handshake.
- Thông báo ngắt kết nối khi thiếu dữ liệu proxy (no-data-kick-message): Gồm 7 dòng thông báo màu đỏ, trắng, xanh lá và xanh dương nhằm cảnh báo khi client kết nối trực tiếp vào server backend mà không đi qua proxy (hiển thị tên BungeeGuard+ và đường dẫn hướng dẫn docs.nickuc.com/bungeeguard).
- Thông báo ngắt kết nối khi sai token (invalid-token-kick-message): Gồm 5 dòng thông báo màu đỏ và xanh dương, từ chối truy cập khi kết nối có dữ liệu chuyển tiếp BungeeCord nhưng không kèm token hợp lệ (dấu hiệu client cố gắng giả mạo UUID qua giao thức BungeeCord).
- Chế độ ghi log chi tiết (verbose: true): Đang được bật trong config.yml để in chi tiết các lỗi xác thực kết nối ra console phục vụ gỡ lỗi.
- File dự phòng trong thư mục plugin: Hiện diện 1 file .backup-20260829-verbose (1095 bytes) cùng với config.yml (1095 bytes), tổng cộng 2 file (2190 bytes) trong plugins/BungeeGuard.

## 4. Lệnh & Quyền Chính
- Lệnh và quyền: Trong dữ liệu trích xuất từ BungeeGuard.jar (jar_descriptor trả về commands rỗng và permissions_count là 0 do lỗi đọc cấu trúc JAR) cũng như trong plugins/BungeeGuard/config.yml, không có lệnh trong game hay node quyền (permission) nào được khai báo.
- Cơ chế vận hành: BungeeGuard (phiên bản BungeeGuard+ theo tiêu đề file cấu hình và link docs.nickuc.com/bungeeguard) hoạt động hoàn toàn ở tầng kết nối mạng (Login/Handshake listener), không tạo lệnh quản trị cho người chơi sử dụng trong game.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm, rương (crates), tỷ lệ rơi/quay: Không có trong dữ liệu của plugin BungeeGuard.
- Menu GUI, shop, nhiệm vụ, thế giới, quái vật: Không có trong dữ liệu của plugin BungeeGuard. Plugin chỉ xử lý 2 màn hình thông báo kick dạng văn bản (no-data-kick-message và invalid-token-kick-message) khi kết nối bị từ chối ở tầng đăng nhập.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Proxy và hạ tầng kết nối của Purpur/Spigot: Server đang bật settings.bungeecord: true trong spigot.yml, online-mode=false và server-port=30021 trong server.properties, đồng thời tắt Velocity forwarding (proxies.velocity.enabled: false) và đặt proxies.bungee-cord.online-mode: false trong config/paper-global.yml. Vì vậy, BungeeGuard đóng vai trò lớp khóa bắt buộc để ngăn chặn kẻ tấn công kết nối thẳng vào port backend nhằm giả mạo UUID hoặc tên tài khoản admin/người chơi.
- ProtocolLib: Có mặt trong thư mục plugins/, thường được BungeeGuard/BungeeGuard+ sử dụng để can thiệp và đọc dữ liệu handshake gói tin trên các máy chủ Spigot/Paper.
- Các plugin mạng cụm server (LeDatNetwork-Backend, LeDatClone-Backend, LeDatVote-Backend, LeDatChuyenXuBackend): BungeeGuard bảo vệ tính toàn vẹn danh tính UUID/IP của người chơi trước khi dữ liệu tài khoản, số dư xu, hoặc phần thưởng vote được đồng bộ giữa các máy chủ backend.
- Floodgate: Có mặt trong thư mục plugins/ để hỗ trợ người chơi Bedrock. Cần đảm bảo proxy phía trước chèn token BungeeGuard đúng thứ tự với gói tin chuyển tiếp của Floodgate để tránh người chơi Bedrock bị kick nhầm bởi invalid-token-kick-message.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Rủi ro bảo mật độ dài và độ mạnh của token: Token duy nhất trong allowed-tokens chỉ dài 12 ký tự chữ và số (alphanumeric). Theo chuẩn khuyến nghị của BungeeGuard, token cần là chuỗi ngẫu nhiên mạnh có độ dài 64 ký tự trở lên để chống dò tìm hoặc rò rỉ. Cần tạo lại token mới dài hơn và đồng bộ lại với Proxy.
- Lỗi phân tích file JAR (unpack requires a buffer of 32 bytes): Trình trích xuất không đọc được descriptor (plugin.yml/paper-plugin.yml, version, main, authors) từ BungeeGuard.jar (37357 bytes). Có thể file JAR đã bị làm rối/nén bất thường hoặc bị hỏng phần header ZIP. Cần kiểm tra lại tính toàn vẹn và phiên bản thực tế của BungeeGuard.jar khi khởi động server xem có tương thích hoàn toàn với Purpur 1.21.11 hay không, và tải lại bản chính thức từ nguồn tin cậy (như repo BungeeGuard hoặc BungeeGuard+ của nickuc).
- Cấu hình server-ip=0.0.0.0 trên port 30021: Trong server.properties, backend đang lắng nghe trên mọi giao diện mạng (0.0.0.0) thay vì 127.0.0.1 hoặc IP nội bộ VPN/VLAN. Dù đã có BungeeGuard và white-list=true, vẫn bắt buộc phải chặn port 30021 ở tầng firewall (ufw/iptables) chỉ cho phép IP của Proxy kết nối vào, không để BungeeGuard gánh toàn bộ lưu lượng tấn công trực tiếp.
- verbose: true trên môi trường chạy thật: Việc bật verbose=true trong config.yml sẽ ghi log chi tiết mỗi lần có bot quét cổng hoặc kết nối sai token vào server backend, dễ gây tràn file log và giảm hiệu năng I/O nếu bị quét cổng liên tục. Nên tắt verbose: false sau khi đã kiểm tra kết nối proxy ổn định.
- Không đồng nhất ký tự mã màu trong config.yml: Dòng thứ 6 của cả no-data-kick-message và invalid-token-kick-message sử dụng mã màu legacy bằng ký tự section sign trước số 7 trong khi các dòng khác dùng dấu và (&4, &f, &a, &c, &b). Nên đổi về &7 để đồng bộ mã hóa YAML và tránh lỗi hiển thị ký tự lạ khi chỉnh sửa trên các trình soạn thảo khác nhau.
- File dư thừa trong thư mục plugin: Tồn tại file .backup-20260829-verbose (1095 bytes) nằm trong plugins/BungeeGuard/. Nên dọn dẹp ra khỏi thư mục production hoặc chuyển vào thư mục lưu trữ riêng.
- Hướng nâng cấp kiến trúc lâu dài: Server đang chạy Purpur 1.21.11 với bungeecord: true (legacy forwarding) trong spigot.yml và tắt Velocity forwarding trong paper-global.yml. Nếu hệ thống proxy phía trước là Velocity, nên cân nhắc chuyển sang Velocity Modern Forwarding (sử dụng secret key tích hợp sẵn trong paper-global.yml) để đạt bảo mật cao hơn và giảm phụ thuộc vào plugin ngoài như BungeeGuard.
