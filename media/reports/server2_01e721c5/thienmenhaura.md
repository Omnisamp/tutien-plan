# Kênh Báo Cáo Plugin: ThienMenhAura (server2_01e721c5)

- **Mã kênh (Unit ID)**: `thienmenhaura`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `ThienMenhAura.jar`
- **Nhóm chức năng**: Cosmetic & Visual Integration (Tu Tien Realm Aura)
- **Trạng thái**: Đang hoạt động với cấu hình tối giản (1 file config.yml, 19 mốc cảnh giới được ánh xạ sang 14 hiệu ứng GPU và trạng thái off), nhưng metadata file JAR không giải nén được để kiểm tra sâu hơn.

## 1. Vai Trò & Tóm Tắt
Plugin hiển thị hào quang (aura) hiệu ứng GPU theo cảnh giới tu tiên, đồng bộ trực tiếp với tiến trình cảnh giới của người chơi trong TuTienCore và gửi packet cập nhật khi thay đổi.

## 2. Dùng Cho Việc Gì Trong Gameplay
Tạo dấu hiệu nhận diện trực quan cho tiến trình tu luyện của người chơi trong gameplay TuTien Skyblock. Khi người chơi đột phá lên các cảnh giới cao hơn trong TuTienCore (từ Phàm Nhân lên Luyện Khí, Trúc Cơ, Kim Đan, Nguyên Anh cho đến Chuẩn Thánh và các mốc Tiên/Đế), hào quang xung quanh nhân vật tự động thay đổi theo đúng cấp bậc, giúp thể hiện đẳng cấp cảnh giới trong giao tranh, afk hoặc giao lưu tại đảo/spawn. Plugin chỉ hiển thị hiệu ứng thẩm mỹ, không mở khóa cảnh giới hay tăng chỉ số chiến đấu trong TuTienCore.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Chu kỳ kiểm tra cảnh giới (realm-check-ticks): Đặt là 40 ticks (tương đương 2 giây ở mức 20 TPS). Theo mô tả trong config.yml, plugin chỉ poll những người chơi đang bật chế độ /tmaura canhgioi và chỉ gửi packet cập nhật khi có sự thay đổi.
- Tự động bật khi vào server (realm-on-join): Đặt là true, tự động kích hoạt aura theo cảnh giới TuTienCore cho mọi người chơi khi đăng nhập.
- Bộ 14 hiệu ứng GPU và trạng thái tắt (Valid styles): Bao gồm thienmenh, bakhi, huyetsat, hanbang, ssj1, luyenkhi, trucco, nguyenanh, hoathan, luyenhu, dokiep, thientien, thaiat, hongmong, và off. Trong đó style huyetsat có trong danh sách hợp lệ nhưng không được gán cho bất kỳ mốc cảnh giới nào trong bảng realms.
- Bảng ánh xạ 19 mốc cảnh giới (realms): ID 1 (phamnhan -> off), ID 2 (luyenkhi -> luyenkhi), ID 3 (trucco -> trucco), ID 4 (kimdan -> ssj1), ID 5 (nguyenanh -> nguyenanh), ID 6 (hoathan -> hoathan), ID 7 (luyenhu -> luyenhu), ID 8 (daithua -> thienmenh), ID 9 (dokiep -> dokiep), ID 10 (chantien -> hanbang), ID 11 (thientien -> thientien), ID 12 (kimtien -> bakhi), ID 13 (thaiat -> thaiat), ID 14 (daila -> hongmong), ID 15 (chuanthanh -> ssj1), ID 16 (thanhnhan -> thientien), ID 17 (thiende -> ssj1), ID 18 (daoto -> thaiat), ID 19 (hongmong -> hongmong).

## 4. Lệnh & Quyền Chính
- /tmaura canhgioi: Được ghi chú trong plugins/ThienMenhAura/config.yml là chế độ đồng bộ hiệu ứng aura theo cảnh giới thực tế của người chơi trong TuTienCore.
- /tmaura off: Được ghi chú trong plugins/ThienMenhAura/config.yml dùng để tắt aura, trạng thái tắt chỉ giữ đến khi người chơi thoát game (logout), lần đăng nhập sau sẽ bật lại nếu realm-on-join đang là true.
- Các lệnh con khác (nếu có), alias và permission node không thể xác minh từ dữ liệu hiện tại do lỗi đọc descriptor từ ThienMenhAura.jar (unpack requires a buffer of 32 bytes). Trong dữ liệu quét từ LuckPerms và CommandHider trên snapshot không tìm thấy node quyền hay cấu hình ẩn lệnh nào cho tmaura.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Plugin không cấu hình vật phẩm, rương (crates), tỷ lệ rơi (rates), menu GUI, cửa hàng (shop), quái vật (mobs) hay thế giới (worlds). Toàn bộ dữ liệu cấu hình trong plugins/ThienMenhAura chỉ gồm 1 file duy nhất là config.yml (1.319 bytes theo dir_report) chứa danh sách 15 style hợp lệ và bảng ánh xạ 19 mốc cảnh giới.

## 6. Liên Kết Hệ Sinh Thái Plugin
- TuTienCore: ThienMenhAura đọc trực tiếp mốc cảnh giới thực tế của người chơi từ TuTienCore. Đối chiếu với plugins/TuTienCore/realms.yml cho thấy 19 key từ 1 (Phàm Nhân) đến 19 (Hồng Mông) khớp hoàn toàn về ID và tên cảnh giới với bảng realms trong ThienMenhAura/config.yml. Tuy nhiên TuTienCore/realms.yml đang đặt max-realm-id: 15, tức 4 mốc cao nhất (16 thanhnhan, 17 thiende, 18 daoto, 19 hongmong) chưa mở trên server live.
- DeluxeMenus, LuckPerms, CommandHider, Nexo, RPEngine: Không ghi nhận tham chiếu nào tới tmaura hoặc ThienMenhAura trong các plugin này trên snapshot. Không tìm thấy file menu, vật phẩm Nexo hay config RPEngine gắn trực tiếp với 14 style aura của plugin.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc file JAR khi kiểm tra (unpack requires a buffer of 32 bytes trên plugins/ThienMenhAura.jar, dung lượng 32.280 bytes): Không lấy được plugin.yml hay paper-plugin.yml, không xác minh được tác giả, phiên bản, thư viện phụ thuộc (như ProtocolLib/PacketEvents), danh sách lệnh đầy đủ và permission. Cần kiểm tra trực tiếp file JAR gốc trên server để loại trừ rủi ro file JAR bị hỏng header hoặc bị obf/đóng gói bất thường.
- Đồng bộ lệch giữa config và giới hạn TuTienCore: TuTienCore/realms.yml đang giới hạn max-realm-id: 15, nên các mốc 16-19 (thanhnhan, thiende, daoto, hongmong) trong ThienMenhAura/config.yml hiện chưa có giá trị sử dụng thực tế cho tới khi server mở khóa thêm cảnh giới.
- Trùng lặp hiệu ứng ở cảnh giới cao và style dư thừa: Vì chỉ có 14 hiệu ứng GPU nhưng có tới 18 mốc tu luyện (trừ phamnhan là off), nhiều mốc cao phải dùng lại hiệu ứng của mốc thấp hơn (ví dụ ssj1 dùng cho cả kimdan, chuanthanh, thiende; hongmong dùng cho cả daila và hongmong). Trong khi đó style huyetsat được liệt kê hợp lệ nhưng lại bị bỏ trống trong bảng realms.
- Thiếu khả năng tùy biến ngoài config (hardcode cao): Thư mục plugin không có file messages.yml, gui.yml hay shader/particle config. Mọi hiệu ứng, tin nhắn, lệnh và cơ chế gửi packet nhiều khả năng được xử lý cứng trong mã nguồn Java. Ngoài ra chưa có dữ liệu xác minh hoạt động của 14 GPU effects trên client Bedrock (server có Geyser-Spigot và floodgate) hoặc khả năng tương thích an toàn luồng trên Purpur 1.21.11.
- Thiếu kiểm soát phân quyền và an toàn vận hành rõ ràng: Không thấy permission của ThienMenhAura được cấu hình trong LuckPerms hay CommandHider trên snapshot; nếu người chơi có thể chọn tay các style của cảnh giới cao hoặc spam đổi style mà không có cooldown/permission sẽ ảnh hưởng tới giá trị nhận diện cảnh giới và băng thông packet.
