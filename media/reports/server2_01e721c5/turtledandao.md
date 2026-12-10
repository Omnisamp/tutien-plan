# Kênh Báo Cáo Plugin: TurtleDanDao (server2_01e721c5)

- **Mã kênh (Unit ID)**: `turtledandao`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Hệ thống nghề nghiệp và Luyện đan (Tu tiên)
- **Trạng thái**: Chỉ có thư mục cấu hình trong snapshot (kind: plugin_dir_only, jar_name: null, jar_descriptor: null), chỉ có 1 tệp plugins/TurtleDanDao/config.yml với enabled: true.

## 1. Vai Trò & Tóm Tắt
Plugin nghề Luyện đan (Đan Đạo) trong hệ sinh thái Turtle trên máy chủ Tu tiên Skyblock server2_01e721c5, nhưng trong snapshot hiện tại chỉ tồn tại duy nhất thư mục chứa tệp plugins/TurtleDanDao/config.yml (440 bytes) và không kèm tệp JAR hay descriptor.

## 2. Dùng Cho Việc Gì Trong Gameplay
TurtleDanDao đóng vai trò là plugin nghề nghiệp Luyện đan (Đan Đạo) trong máy chủ Tu tiên Skyblock. Theo các tham số và ghi chú trong plugins/TurtleDanDao/config.yml, người chơi phát triển cấp độ nghề luyện đan tối đa tới cấp 100, đưa công thức vào hàng đợi (tối đa 5 lượt), thao tác luyện đan bằng nhấp chuột đơn lẻ thay vì kéo giữ theo kiểu vanilla, tự canh lửa thủ công cho các đan dược đặc biệt hoặc đan dược bậc 3 trở lên, và hoàn thành ủy thác hằng ngày (nộp 3 Hoi Xuan Dan để nhận 200 EXP nghề cùng 3 điểm nghiên cứu, reset lúc 00:00 giờ Việt Nam). Do snapshot chỉ có 1 tệp cấu hình 440 bytes và không có tệp JAR, toàn bộ phần hiện thực chi tiết trong game chỉ được biết qua mô tả của config.yml chứ chưa thể kiểm chứng logic thực thi thực tế.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Trạng thái kích hoạt: enabled: true trong plugins/TurtleDanDao/config.yml.
- Cơ chế thao tác: vanilla-hold-drag.enabled đặt là false. Theo ghi chú cấu hình, cơ chế luyện đan dùng từng lượt nhấp chuột riêng lẻ, không dùng thao tác giữ kéo (hold-drag) và không dùng khối bao riêng (private block shell).
- Quy tắc phiên bản 1 (ghi nhận qua chú thích trong config.yml): giới hạn cấp độ nghề là 100 (profession cap 100), giới hạn hàng đợi luyện đan là 5 (queue cap 5), thời điểm đặt lại hằng ngày là 00:00 theo giờ Việt Nam.
- Danh sách công thức bắt buộc canh thủ công (manual-only-recipes): wiki_bao_menh_dan và wiki_cuu_chuyen_hoan_hon_dan.
- Quy tắc công thức bậc cao (ghi nhận qua chú thích): toàn bộ công thức không phải mặc định từ bậc 3 trở lên (tier 3+) đều yêu cầu canh luyện thủ công (manual tending).
- Nhiệm vụ hằng ngày (ghi nhận qua chú thích): nộp 3 Hoi Xuan Dan để nhận 200 EXP nghề nghiệp và 3 điểm nghiên cứu (research), thực hiện 1 lần mỗi ngày.

## 4. Lệnh & Quyền Chính
- Không có dữ liệu lệnh hoặc quyền hạn trong snapshot vì thiếu tệp JAR, plugin.yml và paper-plugin.yml (jar_name: null, jar_descriptor: null).
- Không tìm thấy cấu hình lệnh hoặc permission liên quan đến TurtleDanDao trong các tệp cấu hình của những plugin khác thuộc snapshot server2_01e721c5.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Công thức hoặc đan dược được liệt kê trong manual-only-recipes: wiki_bao_menh_dan, wiki_cuu_chuyen_hoan_hon_dan.
- Vật phẩm nhiệm vụ hằng ngày được nêu trong ghi chú config.yml: Hoi Xuan Dan (số lượng yêu cầu 3 viên mỗi ngày, thưởng 200 profession EXP và 3 research).
- Rương, shop, quái vật, thế giới, tỷ lệ rơi và tệp menu: không có bất kỳ tệp cấu hình menu (.yml), bảng công thức, shop, mob hay world nào khác ngoài plugins/TurtleDanDao/config.yml (tổng 1 tệp, 440 bytes).

## 6. Liên Kết Hệ Sinh Thái Plugin
- Trong snapshot server2_01e721c5 có nhiều thư mục thuộc bộ Turtle*, TuTien* và Rozen* (như TurtleCore, TurtleSoloMedicine, TurtleGarden, TurtleItem, TuTienCore, RozenMenu), tuy nhiên kết quả rà soát toàn bộ các tệp cấu hình đã tải về không ghi nhận tham chiếu trực tiếp nào tới TurtleDanDao, wiki_bao_menh_dan, wiki_cuu_chuyen_hoan_hon_dan hoặc Hoi Xuan Dan.
- Không có tệp JAR để xác minh API phụ thuộc vào Vault, PlaceholderAPI, TurtleCore hoặc hệ thống TuTien trên Purpur 1.21.11.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu tệp JAR và plugin descriptor trong snapshot: không thể xác minh plugin này có đang chạy thực tế trên Purpur 1.21.11 hay chỉ là thư mục cấu hình còn sót lại, đồng thời không thể kiểm tra lệnh, quyền hạn, mức tiêu thụ hiệu năng hay lỗi xung đột luồng.
- Dấu hiệu hardcode cao trong thiết kế: các thông số cốt lõi như cấp tối đa 100, hàng đợi tối đa 5, giờ reset 00:00 Việt Nam, ngưỡng bậc 3+ và phần thưởng nhiệm vụ ngày (3 Hoi Xuan Dan đổi 200 profession EXP và 3 research) chỉ nằm trong dòng chú thích (#) của config.yml chứ không có khóa YAML để quản trị viên chỉnh sửa.
- Thiếu hoàn toàn cấu hình giao diện và nội dung mở rộng: không có tệp messages.yml, menus, recipes hay cơ chế định nghĩa công thức động; tên định danh wiki_bao_menh_dan, wiki_cuu_chuyen_hoan_hon_dan và Hoi Xuan Dan đang ở dạng tiếng Việt không dấu.
- Cần đối chiếu trực tiếp trên máy chủ gốc xem tệp TurtleDanDao.jar có tồn tại hay đã bị gỡ bỏ trước khi quyết định nâng cấp, viết lại cấu hình chuẩn hóa hoặc dọn dẹp thư mục dư thừa.
