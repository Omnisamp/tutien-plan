# Kênh Báo Cáo Plugin: MCGUI (server2_01e721c5)

- **Mã kênh (Unit ID)**: `mcgui`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Giao diện UI và Màn hình HTML-to-Map (Plugin dữ liệu tồn dư, thiếu file JAR)
- **Trạng thái**: Không hoạt động - chỉ còn thư mục dữ liệu plugins/MCGUI, không có file JAR trên server

## 1. Vai Trò & Tóm Tắt
MCGUI là plugin hiển thị giao diện web (HTML/CSS/JS) lên hệ thống bản đồ và màn hình tương tác trong Minecraft. Trên server server2_01e721c5 (Purpur 1.21.11), plugin này đang ở trạng thái không hoạt động (plugin_dir_only): danh sách 132 file JAR trong plugins không có MCGUI.jar, chỉ còn thư mục plugins/MCGUI chứa 36 file (3.8 MB) và một file manifest thử nghiệm cũ nằm bên plugin RozenMenu.

## 2. Dùng Cho Việc Gì Trong Gameplay
MCGUI là plugin dựng giao diện từ mã HTML, CSS, JavaScript và ảnh PNG để vẽ lên bản đồ (Map/Item Frame) hoặc cửa sổ góc nhìn người chơi trong game. Trong gameplay TuTien Skyblock, plugin này được định hướng để tạo bảng thông tin tương tác trên tường (walls) hoặc menu hiện đại thay cho chest GUI truyền thống, và từng được thử nghiệm làm bộ render giao diện cho RozenMenu. Tuy nhiên ở trạng thái hiện tại của server, plugin này không có file JAR để chạy mà chỉ còn lại thư mục cấu hình và tài nguyên cũ.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Thư mục trang UI: pages-folder là pages, bật live-reload: true, cho phép trang cá nhân sharing.personal-pages: true, hỗ trợ import từ https://mcgui.dev/api/builder/ui/page/.
- Hiển thị giao diện góc nhìn (views): tỷ lệ 16x9, chiều cao 576, default-fov: 70, pointer-speed: 1.0, client-pointer: true, hover-layers: 0, debug-pointer: false, bật click-sound: true, bước cuộn scroll-step: 80.
- Màn hình tường trong thế giới (walls): pixels-per-map: 128, cuộn chuột scroll-wheel: true, chuột phải mở toàn màn hình right-click-fullscreen: true.
- Bộ nhớ đệm và hiệu năng render: animation-fps: 10, render-timeout: 2 giây, cpu-threads: 1, tile-shift: true, park-pictures-after: 5, hover-ahead: 4, hover-ahead-cpu: 0.5, hover-repaints: 64 MB, first-pictures: 64 entries và 128 MB, map-id-base: 2000000000.
- Truyền tải màn hình (screens): max-bytes-per-second-per-player: 8000000, view-distance: 48, reach: 8, shared-compression: true.
- Resource pack ngoài (resource-pack): mode: external, bind: 0.0.0.0, port: 25602, public-url để trống, required: false, prompt tiếng Anh yêu cầu pack để hiển thị đủ màu.
- Bảo mật và tiện ích: allow-web: false, allow-private-hosts: false, telemetry: false, update-check: false, builder-mark: false, debug: false. Prefix chat là MCGUI với bảng màu hex (#3670f8, #555555, #aaaaaa, #ffffff, #ff5555, #55ff55, #ffff55).

## 4. Lệnh & Quyền Chính
- Không có thông tin lệnh và quyền trong jar_descriptor do server thiếu file MCGUI.jar (jar_name: null, jar_descriptor: null).
- Trong plugins/MCGUI/config.yml ghi nhận gui-alias: false và ui-alias: false (không chiếm dụng alias /gui và /ui).
- Không tìm thấy node quyền liên quan đến mcgui trong cấu hình LuckPerms hoặc commands.yml của server.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- MCGUI không cấu hình vật phẩm, rương quà, quái vật, thế giới hay shop. Thư mục plugins/MCGUI gồm 36 file (tổng 3,799,366 bytes): 1 file config.yml, 8 file .html, 2 file .css, 1 file .js, 22 file .png, 1 file .zip, 1 file không đuôi, cùng hai thư mục libs và pack bị bỏ qua khi trích xuất text.
- Dữ liệu giao diện mẫu duy nhất gắn với MCGUI nằm tại plugins/RozenMenu/ui/demo_ui.json và demo_ui.manifest.json: khung 768x448, tiêu đề Native UI Demo (THIẾT KẾ GIAO DIỆN), có ô nhập tìm kiếm và 5 nút trong khung cuộn gồm Phần thưởng hiếm - Kiếm Thanh Phong, Phần thưởng sử thi - Ấn Huyết Nguyệt, Vật phẩm truyền thuyết - Hồn Phiên, Lăn chuột trong khung này, Mỗi khung cuộn hoạt động riêng, cùng nút ĐÓNG. Đây chỉ là file demo, không phải menu gameplay đang hoạt động.

## 6. Liên Kết Hệ Sinh Thái Plugin
- RozenMenu: Tệp plugins/RozenMenu/ui/demo_ui.manifest.json khai báo renderer là mcgui-html và yêu cầu MCGUI phiên bản 0.8.3 (client-mod: false) cho tài liệu thử nghiệm demo_ui. Tuy nhiên plugins/RozenMenu/config.yml thực tế không dùng MCGUI mà vận hành menu qua DialogEngine và client-shader.
- Không có plugin nào khác trong server (DeluxeMenus, TuTien, Turtle, SuperiorSkyblock2, LuckPerms) tham chiếu tới MCGUI hoặc cổng 25602.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Tồn dư thư mục plugin đã gỡ bỏ: Server không có MCGUI.jar nhưng vẫn giữ 36 file (gần 3.8 MB) trong plugins/MCGUI, và thực tế hệ thống UI mới đang chạy bằng DialogEngine-0.5.0.jar cùng RozenMenu-1.0.0.jar. Nên kiểm tra, sao lưu rồi xóa thư mục này nếu không còn nhu cầu sử dụng để tránh nhầm lẫn khi bảo trì.
- Cấu hình resource pack bị thiếu nếu bật lại: resource-pack.mode đang đặt external tại 0.0.0.0:25602 nhưng public-url để trống và required: false. Nếu nạp lại JAR, người chơi sẽ không nhận được link tải resource pack hiển thị đủ màu và có thể bị chặn port 25602 nếu không mở firewall riêng (server-port chính là 19021).
- Rủi ro nghẽn băng thông và CPU khi hoạt động: screens.max-bytes-per-second-per-player đạt tới 8000000 (khoảng 8 MB/s mỗi người chơi) trong khi cpu-threads chỉ có 1 và animation-fps là 10. Với max-players 300 và có người chơi Bedrock qua floodgate, nếu mở lại màn hình động sẽ dễ gây nghẽn luồng render hoặc giật mạng.
- Bảo mật kết nối web được thiết lập an toàn: allow-web: false và allow-private-hosts: false giúp ngăn chặn rủi ro SSRF nếu trang HTML/JS có mã gọi mạng ngoài hoặc mạng nội bộ.
- Dữ liệu demo trong RozenMenu/ui vẫn còn chuỗi tiếng Việt: File demo_ui.json và demo.json tham chiếu tới mcgui-html vẫn chứa text thử nghiệm tiếng Việt như THIẾT KẾ GIAO DIỆN, Kiếm Thanh Phong, Ấn Huyết Nguyệt, Hồn Phiên.
