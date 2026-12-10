# Kênh Báo Cáo Plugin: TurtlePacketDisplays (server2_01e721c5)

- **Mã kênh (Unit ID)**: `turtlepacketdisplays`
- **Loại**: `jar_only` | **JAR**: `TurtlePacketDisplays.jar`
- **Nhóm chức năng**: Hiển thị trực quan qua gói tin mạng (Packet Display / Hologram, chưa xác minh đầy đủ do chỉ có file JAR)
- **Trạng thái**: Chỉ tồn tại file JAR trên máy chủ (jar_only), không có thư mục cấu hình và bị lỗi đọc descriptor trong snapshot

## 1. Vai Trò & Tóm Tắt
TurtlePacketDisplays (plugins/TurtlePacketDisplays.jar, dung lượng 405349 bytes, khoảng 395.8 KB) là một plugin thuộc bộ Turtle nội bộ trên máy chủ server2_01e721c5 (Purpur 1.21.11, build 1.21.11-170-4ca6916). Trong dữ liệu snapshot thực tế, plugin chỉ có duy nhất file JAR, không có thư mục cấu hình đi kèm và trình trích xuất metadata gặp lỗi "unpack requires a buffer of 32 bytes", do đó chưa thể xác minh chính xác phiên bản, main class cũng như toàn bộ logic bên trong.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong dữ liệu thực tế thu thập được, chưa có tài liệu cấu hình hay mã nguồn để khẳng định trực tiếp cơ chế vận hành của TurtlePacketDisplays. Dựa trên tên gọi TurtlePacketDisplays và sự xuất hiện của thư mục gốc codex-packet-displays-main-20261125-2320 trong snapshot_index.json, có thể suy đoán plugin này dùng để tạo và quản lý các thực thể hiển thị (Display entity hoặc chữ nổi/hologram) gửi trực tiếp bằng gói tin mạng (packet) tới client người chơi trên server TuTien Skyblock, nhằm giảm tải thực thể thật phía máy chủ khi hiển thị bảng thông tin, hiệu ứng hoặc chỉ dẫn trong game. Tuy nhiên, đây mới chỉ là suy luận từ tên gọi và bối cảnh máy chủ, chưa có bằng chứng trực tiếp từ cấu hình hay plugin.yml do plugin ở trạng thái jar_only và không có config.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- File triển khai thực tế: plugins/TurtlePacketDisplays.jar với kích thước 405349 bytes (khoảng 395.8 KB, dung lượng khá lớn cho thấy nhiều khả năng chứa sẵn logic xử lý hoặc đóng gói kèm thư viện phụ trợ).
- Không có thư mục dữ liệu cấu hình: không tìm thấy plugins/TurtlePacketDisplays trong danh sách thư mục plugin (dir_report: null, sample_files: [], config_excerpts: {}).
- Không có tệp YAML cấu hình thông số hiển thị, khoảng cách nhìn, tốc độ cập nhật packet, nội dung văn bản, màu sắc hay giao diện nào được trích xuất.
- Metadata từ file JAR đều trống hoặc null (descriptor_type: null, name: null, version: null, main: null, description: null, authors: []) do lỗi trình đọc file nén "unpack requires a buffer of 32 bytes".

## 4. Lệnh & Quyền Chính
- Không trích xuất được lệnh nào từ TurtlePacketDisplays.jar (commands: {}) do lỗi "unpack requires a buffer of 32 bytes" khi đọc plugin.yml hoặc paper-plugin.yml.
- Số lượng quyền ghi nhận được bằng 0 (permissions_count: 0) vì không đọc được descriptor của JAR và không có tệp cấu hình ngôn ngữ hay phân quyền đi kèm.
- Kiểm tra tệp commands.yml ở thư mục gốc máy chủ cũng không thấy alias lệnh nào trỏ về TurtlePacketDisplays.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm, rương và tỷ lệ: không có bất kỳ dữ liệu vật phẩm, rương (crate) hay bảng tỷ lệ nào được ghi nhận cho TurtlePacketDisplays trong snapshot.
- Menu, shop, thế giới và quái vật: không có tệp cấu hình menu GUI, cửa hàng, danh sách thế giới hay quái vật nào thuộc về TurtlePacketDisplays.
- Lưu ý: việc vắng mặt hoàn toàn cấu hình ngoài cho thấy plugin này hoặc là thư viện/module hiển thị chạy ngầm theo cấu hình cứng trong code, hoặc nhận dữ liệu hiển thị từ plugin khác qua API nội bộ, hoặc chưa từng sinh thư mục cấu hình khi chạy.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Thông tin depend và softdepend trong jar_descriptor đều rỗng ([]) do lỗi trích xuất JAR, nên chưa xác định được TurtlePacketDisplays phụ thuộc bắt buộc vào PacketEvents hay ProtocolLib.
- Trên máy chủ server2_01e721c5 đang cài đồng thời nhiều plugin xử lý packet và hiển thị gồm packetevents-spigot-2.12.0.jar, ProtocolLib.jar, HamsterAPI.jar, FancyHolograms-2.10.0.188.jar, TurtleDamageIndicator.jar, LibsDisguises-11.0.16.jar, ViaVersion-5.12.3-SNAPSHOT.jar, ViaBackwards-5.12.3-SNAPSHOT.jar và floodgate-spigot.jar.
- Trong thư mục gốc của snapshot (root_dirs tại snapshot_index.json) ghi nhận sự tồn tại của thư mục codex-packet-displays-main-20261125-2320, cho thấy dấu vết liên quan đến đợt triển khai hoặc sao lưu nhánh mã nguồn packet-displays vào ngày 2026-11-25.
- Tìm kiếm chéo trong toàn bộ các tệp cấu hình thuộc thư mục plugins/ của server2_01e721c5 (bao gồm các plugin Turtle khác như TurtleCore, TurtleGarden, TurtleEvent, TurtleDamageIndicator, TurtleAuction) không phát hiện tham chiếu tên trực tiếp tới TurtlePacketDisplays hay packetdisplays.
- Trong plugins/PlugManX/config.yml, danh sách ignored-plugins chỉ liệt kê PlugMan, PlugManX, PlugManBungee, ViaVersion, ViaBackwards, ViaRewind, ProtocolSupport và ProtocolLib, không có tên TurtlePacketDisplays.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc metadata JAR khi kiểm toán: TurtlePacketDisplays.jar (405349 bytes) trả về lỗi "unpack requires a buffer of 32 bytes" (tương tự nhiều file JAR khác trong snapshot_index.json), khiến quá trình audit không kiểm tra được phiên bản build, tác giả, API version, danh sách depend/softdepend, lệnh và quyền thực tế.
- Không thể cấu hình hoặc tinh chỉnh ngoài code: vì không có thư mục plugins/TurtlePacketDisplays và config_excerpts rỗng, quản trị viên không thể thay đổi thông số hiển thị, giới hạn khoảng cách, tần suất gửi packet hay tắt bớt hiệu ứng nếu có sự cố hiệu năng mà không mở hoặc biên dịch lại file JAR.
- Rủi ro tương thích packet trên Purpur 1.21.11 và đa phiên bản: server chạy Purpur 1.21.11 kèm ViaVersion 5.12.3, ViaBackwards 5.12.3 và Floodgate (Bedrock). Nếu TurtlePacketDisplays tự tạo hoặc chỉnh sửa gói tin thực thể Display (TextDisplay, BlockDisplay, ItemDisplay) ở tầng NMS hoặc packet thô thay vì dùng API chuẩn, có nguy cơ sai lệch metadata entity giữa các phiên bản client hoặc hiển thị lỗi trên client Bedrock qua Geyser/Floodgate.
- Khuyến nghị kiểm tra trực tiếp file JAR và log khởi động: cần lấy trực tiếp file plugins/TurtlePacketDisplays.jar (và đối chiếu thư mục codex-packet-displays-main-20261125-2320 nếu còn mã nguồn trên máy chủ) để đọc plugin.yml/paper-plugin.yml, kiểm tra log console lúc server bật xem plugin có load thành công hay không, xác minh nó hook vào PacketEvents hay ProtocolLib, và rà soát tính an toàn luồng nếu có kế hoạch chạy đa luồng hoặc chuyển sang Folia.
- Bảo mật thông tin: dữ liệu snapshot của TurtlePacketDisplays không chứa mật khẩu, API key hay token bí mật nào.
