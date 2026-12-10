# Kênh Báo Cáo Plugin: HamsterAPI (server2_01e721c5)

- **Mã kênh (Unit ID)**: `hamsterapi`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `HamsterAPI.jar`
- **Nhóm chức năng**: Thư viện hệ thống và xử lý packet Netty
- **Trạng thái**: Đã cài đặt trong thư mục plugins với file HamsterAPI.jar và plugins/HamsterAPI/config.yml, tuy nhiên dữ liệu jar_descriptor chưa đọc được metadata bên trong JAR do lỗi giải nén buffer 32 bytes.

## 1. Vai Trò & Tóm Tắt
Plugin thư viện nền kích thước nhỏ với HamsterAPI.jar nặng 55,625 bytes và thư mục cấu hình plugins/HamsterAPI chỉ gồm một file config.yml duy nhất thiết lập debug: false. Không có thành phần giao diện hay nội dung gameplay nào được cấu hình tại đây.

## 2. Dùng Cho Việc Gì Trong Gameplay
HamsterAPI là plugin thư viện nền, không tạo ra tính năng gameplay trực tiếp cho người chơi. Trong hệ thống server TuTien Skyblock Purpur 1.21.11, plugin này đóng vai trò cung cấp API cấp thấp về kết nối mạng Netty và xử lý gói tin cho các plugin bảo mật hoặc chống khai thác lỗi khác sử dụng nếu được liên kết, không trực tiếp can thiệp vào tiến trình chơi, tu luyện hay đảo skyblock.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- plugins/HamsterAPI/config.yml có dung lượng 12 bytes, chỉ chứa duy nhất một dòng cấu hình là debug: false nhằm tắt chế độ xuất log gỡ lỗi ra console.
- Thư mục plugins/HamsterAPI chỉ có duy nhất 1 file là config.yml, không có file ngôn ngữ, file dữ liệu hay thư mục con nào khác.

## 4. Lệnh & Quyền Chính
- Không ghi nhận lệnh nào trong dữ liệu trích xuất của HamsterAPI, trường commands trong jar_descriptor đang rỗng.
- Không ghi nhận quyền hạn nào trong dữ liệu trích xuất, trường permissions_count bằng 0. Lưu ý file HamsterAPI.jar bị lỗi đọc descriptor nên chưa xác minh được nội dung plugin.yml bên trong file JAR.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương quà, tỷ lệ rơi, menu giao diện, lệnh người chơi, thế giới, quái vật hay cửa hàng nào được khai báo trong dữ liệu của HamsterAPI.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Không tìm thấy chuỗi HamsterAPI trong các file cấu hình YAML hay thư mục logs của các plugin khác trong snapshot server2_01e721c5.
- Server có cài đặt plugins/ExploitFixer.jar dung lượng 742,988 bytes cùng nhiều plugin xử lý packet khác như ProtocolLib, Matrix, IllegalStack, LPX. Theo kiến trúc thường thấy của hệ sinh thái plugin 2LS, HamsterAPI thường được cài để làm thư viện nền cho ExploitFixer, tuy nhiên trong snapshot này jar_descriptor của cả HamsterAPI.jar và ExploitFixer.jar đều bị lỗi khi đọc nên chưa xác nhận được khai báo depend hay softdepend từ manifest.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi trích xuất metadata file JAR: jar_descriptor của HamsterAPI.jar báo lỗi unpack requires a buffer of 32 bytes, khiến thông tin descriptor_type, name, version, main, authors, depend, softdepend, commands và permissions_count đều rỗng hoặc null. Cần kiểm tra trực tiếp file plugin.yml bên trong HamsterAPI.jar trên server gốc để biết chính xác phiên bản và tác giả.
- Rủi ro tương thích trên Purpur 1.21.11: các thư viện can thiệp Netty và packet cấp thấp như HamsterAPI phụ thuộc rất chặt chẽ vào phiên bản Minecraft và Netty của server. Nếu phiên bản HamsterAPI đang dùng quá cũ so với Purpur 1.21.11, plugin có thể gặp lỗi khi gắn channel listener lúc người chơi đăng nhập hoặc làm plugin phụ thuộc hoạt động sai lệch. Cần kiểm tra log khởi động server thật để xác nhận không có lỗi NMS hay Netty.
- Trạng thái cấu hình debug: false là phù hợp cho môi trường vận hành chính thức vì giúp tránh đầy log console. Chỉ nên tạm chuyển sang true khi cần truy vết sự cố mất kết nối hoặc lỗi gói tin liên quan đến packet.
- Nguy cơ dư thừa plugin: vì trong dữ liệu YAML và log snapshot không thấy plugin nào tham chiếu trực tiếp đến HamsterAPI, cần kiểm tra file plugin.yml của ExploitFixer.jar và các plugin bảo mật khác trên server gốc. Nếu không có plugin nào còn khai báo depend hay softdepend tới HamsterAPI, có thể xem xét gỡ bỏ để giảm tải nghe gói tin không cần thiết.
