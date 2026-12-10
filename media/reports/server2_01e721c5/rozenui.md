# Kênh Báo Cáo Plugin: RozenUI (server2_01e721c5)

- **Mã kênh (Unit ID)**: `rozenui`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: UI / Menu tương tác góc nhìn (Plugin không còn file JAR)
- **Trạng thái**: Không hoạt động / Chỉ còn thư mục cấu hình (Thiếu file JAR, còn 1 file config.yml 572 bytes)

## 1. Vai Trò & Tóm Tắt
RozenUI trên server `server2_01e721c5` hiện ở trạng thái `plugin_dir_only` (chỉ có thư mục `plugins/RozenUI` với 1 file `config.yml`, không có file `.jar` và không có `plugin.yml`/`paper-plugin.yml`). Cấu hình cho thấy đây là plugin tạo menu con trỏ góc nhìn (nhìn vào vùng `yaw`/`pitch` và chuột trái để chạy lệnh) với 2 action mặc định/thử nghiệm là `SERVER SHOP` (`/shop`) và `CLOSE` (`/rozenui stop`).

## 2. Dùng Cho Việc Gì Trong Gameplay
RozenUI là hệ thống giao diện tương tác theo góc nhìn người chơi trong không gian 3D (thay vì mở rương GUI truyền thống): hiển thị một con trỏ dấu `+` ở cự ly gần (`1.5`), khi người chơi xoay camera nhìn vào vùng góc `yaw`/`pitch` định sẵn rồi chuột trái thì kích hoạt lệnh tương ứng. Trong cấu hình hiện có, giao diện này được thiết lập tối giản gồm 2 nút chọn bằng mắt là mở cửa hàng server (`SERVER SHOP` qua lệnh `shop`) và đóng giao diện (`CLOSE` qua lệnh `rozenui stop`). Tuy nhiên, trên snapshot hiện tại plugin không có file JAR nên tính năng này thực tế không hoạt động trên server đang chạy mà chỉ còn thư mục dữ liệu cấu hình sót lại (hoặc đang thử nghiệm chưa hoàn thiện).

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Chế độ gỡ lỗi: `debug: true` đang bật trong `plugins/RozenUI/config.yml`.
- Cấu hình con trỏ (`menu.cursor`): hiển thị chuỗi `"+"`, khoảng cách `distance: 1.5`, kích thước `scale: 0.5`, độ lệch góc `yaw-offset: 0.0`, `pitch-offset: 0.0`.
- Cơ chế vùng nhìn kích hoạt lệnh (`actions`): khớp theo thứ tự từ trên xuống (vùng khớp đầu tiên thắng), người chơi nhìn vào vùng góc `yaw`/`pitch` rồi chuột trái để chạy lệnh theo `executor` (`player` hoặc `console`).
- Action `shop` (`SERVER SHOP`): vùng góc ngang `min-yaw: -20.0` đến `max-yaw: 20.0`, góc dọc `min-pitch: -15.0` đến `max-pitch: 15.0`, chạy lệnh `shop` với `executor: player`.
- Action `close` (`CLOSE`): vùng góc ngang `min-yaw: -12.0` đến `max-yaw: 12.0`, góc dọc `min-pitch: 20.0` đến `max-pitch: 45.0`, chạy lệnh `rozenui stop` với `executor: player`.

## 4. Lệnh & Quyền Chính
- Lệnh quan sát thấy trong cấu hình plugins/RozenUI/config.yml: `shop` (được action `shop` gọi dưới quyền `player`), `rozenui stop` (được action `close` gọi dưới quyền `player` để tắt giao diện RozenUI).
- Placeholder được ghi chú trong comment config.yml: `%player%` (thay bằng tên người chơi khi chạy lệnh qua `player` hoặc `console`).
- Quyền hạn (permissions) và file plugin.yml / paper-plugin.yml: không có dữ liệu do không có file JAR (`jar_name: null`, `jar_descriptor: null`).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu `RozenUI` (`plugins/RozenUI/config.yml`): không dùng rương ô slot mà dùng 2 vùng góc nhìn: vùng 1 tên `SERVER SHOP` (`yaw` từ -20.0 đến 20.0, `pitch` từ -15.0 đến 15.0, lệnh `shop`), vùng 2 tên `CLOSE` (`yaw` từ -12.0 đến 12.0, `pitch` từ 20.0 đến 45.0, lệnh `rozenui stop`).
- Vật phẩm, rương gacha, tỷ lệ rơi, thế giới, quái vật, bảng giá shop riêng: không có dữ liệu cấu hình trong `plugins/RozenUI` (chỉ có duy nhất 1 file `config.yml` dung lượng 572 bytes).

## 6. Liên Kết Hệ Sinh Thái Plugin
- Kết nối lệnh `shop`: action `shop` (`SERVER SHOP`) gọi trực tiếp lệnh `/shop` dưới danh nghĩa người chơi. Trên snapshot `server2_01e721c5` có plugin `ShopGUIPlus-1.113.0.jar` (menu chính dùng lệnh `/shop`, tiêu đề `&8Cửa hàng thiên giới`), nên lệnh này trỏ vào hệ thống cửa hàng của server nếu `RozenUI` được cài đặt.
- Nhóm plugin Rozen trên cùng server: snapshot có các plugin `RozenMenu-1.0.0.jar`, `RozenDungeon-1.0.0-SNAPSHOT.jar`, `RozenBossHitbox-1.0.0.jar`, `RozenBannerInventoryFix-1.0.0.jar`, `RozenPackGuard-1.0.0.jar` và thư mục `RozenCaptcha` (cũng không có JAR). Tuy nhiên không tìm thấy tham chiếu chéo tới `rozenui` trong các file cấu hình khác của snapshot.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu file JAR thực thi: `jar_name: null` trong snapshot `server2_01e721c5` nghĩa là `RozenUI` không được nạp khi Purpur 1.21.11 khởi động. Mọi lệnh `rozenui stop` hoặc giao diện con trỏ sẽ không tồn tại trong game trừ khi file JAR được bổ sung lại. Nếu plugin đã bị gỡ bỏ hoặc thay thế bởi `RozenMenu-1.0.0.jar`, thư mục `plugins/RozenUI` là dữ liệu dư thừa nên dọn dẹp.
- `debug: true` đang bật: nếu triển khai lại file JAR lên server production, việc để `debug: true` có thể gây spam console log hoặc hiển thị thông tin góc nhìn cho người chơi, làm giảm hiệu năng I/O log và lộ cấu trúc lệnh. Cần chuyển về `debug: false` trước khi chạy thật.
- Cấu hình còn ở mức mẫu thử nghiệm (2 action): chỉ có `SERVER SHOP` và `CLOSE` với tên tiếng Anh cơ bản, chưa có nút nào kết nối tới TuTien, SuperiorSkyblock2 hay RozenDungeon, cho thấy plugin nhiều khả năng chỉ mới được test sơ bộ rồi gỡ JAR khỏi server.
- Không thể kiểm chứng tương thích Paper/Purpur 1.21.11, Folia hay lỗi bảo mật nội bộ ở mức bytecode do không có file JAR (`jar_descriptor: null`). Về mặt cấu hình YAML hiện tại không chứa mật khẩu, token hay dữ liệu nhạy cảm.
