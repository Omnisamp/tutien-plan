# Kênh Báo Cáo Plugin: ajLeaderboards (server1_7943d656)

- **Mã kênh (Unit ID)**: `ajleaderboards`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `ajLeaderboards-2.11.0.jar`
- **Nhóm chức năng**: Bảng xếp hạng và Hologram (Leaderboards / Display Holograms)
- **Trạng thái**: Đang bật và hoạt động một phần (chỉ dùng tính năng leaderboard-holograms.tu-tien-dual; chưa sử dụng placeholder xếp hạng %ajlb_...% ở các plugin khác).

## 1. Vai Trò & Tóm Tắt
Plugin xếp hạng và trình chiếu hologram bảng top (phiên bản ajLeaderboards-2.11.0.jar được tùy biến bổ sung module leaderboard-holograms), hiện đang hoạt động chủ yếu để hiển thị hologram xoay trang Tu Tiên tại world spawn.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong hệ thống Tu Tiên / MMORPG, ajLeaderboards được cài đặt với mục đích quản lý và xếp hạng chỉ số người chơi theo thời gian thực và theo chu kỳ (ngày, tuần, tháng, năm). Tuy nhiên trên thực tế cấu hình của server1_7943d656, tính năng lưu trữ bảng xếp hạng %ajlb_...% gần như không được khai thác, mà plugin chủ yếu đóng vai trò trình chiếu 1 bảng hologram xoay vòng 3 trang (Cảnh Giới, Đấu Hạng PvP 1v1, Tông Môn) tại khu vực spawn qua tính năng leaderboard-holograms mở rộng.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Hologram tu-tien-dual (enabled: true): Đặt tại thế giới spawn (tọa độ x: 31.5, y: 62.2, z: -54.5, yaw: 90.0, pitch: 0.0), scale 1.0, line-spacing 0.3, billboard CENTER, tự động đổi slide mỗi 10 giây với hiệu ứng trượt slide-distance 1.5 trong 10 ticks, thanh tiến trình kiểu TEXT và hỗ trợ tương tác qua trang (Java: chuột trái, Bedrock: nhấn nút đánh, tầm nhìn 12.0 block, bán kính 1.5).
- 3 slide trong tu-tien-dual: Slide 1 BẢNG CẢNH GIỚI (Top 1-10 %tutien_top_canhgioi_*%, kèm hạng cá nhân %tutien_top_canhgioi_me% và hướng dẫn /tt); Slide 2 ĐẤU HẠNG MÙA NÀY (Top 1-5 PvP 1v1 %tutien_top_pvp_*%, hướng dẫn /tt pvp); Slide 3 TÔNG MÔN MẠNH NHẤT (Top 1-5 cống hiến %tutien_top_tongmon_*%, hướng dẫn /tt tongmon).
- Hologram main (enabled: false): Cấu hình cũ chưa xóa ở thế giới Main (x: -726.44, y: 65.77, z: -638.24) với 2 bảng prisoncore_mined_blocks (TOP BLOCKS) và vault_eco_balance (TOP GOLD), thanh tiến trình kiểu ITEM (LIME_CONCRETE / LIGHT_GRAY_CONCRETE).
- Cập nhật và lưu trữ thống kê: stat-refresh 1200 ticks (60 giây), update-on-join: true, update-on-leave: true, require-zero-validation: true, check-cache-on-update: true, blocking-fetch: auto, only-update: [] (rỗng), offline-update-boards: [] (rỗng), extras chỉ có mặc định statistic_player_kills, value-names chỉ có statistic_player_kills%kills.
- Chu kỳ reset và lịch sử: reset-save-positions: 10, reset-save-types gồm DAILY, WEEKLY, MONTHLY, YEARLY, reset-weekly-on: sunday (00:00 Chủ nhật).
- Cơ sở dữ liệu cache_storage.yml: Đang sử dụng method: h2 (lưu tại file .db trong thư mục plugin, tổng dung lượng thư mục 179,479 bytes). Các tham số MySQL (127.0.0.1:3306, database mc, table_prefix ajlb_) đang để mặc định và chưa kích hoạt.
- messages.yml: Giữ nguyên tiếng Anh mặc định cho định dạng biển (signs.top.default), rút gọn số (k, m, t, b, q, qi, sx, sp, o, n, d, ud), thời gian (w, d, h, m, s), giá trị trống (---), và skin mặc định khi thiếu người chơi (Superman00800).

## 4. Lệnh & Quyền Chính
- Lưu ý dữ liệu jar_descriptor bị lỗi đọc file JAR (unpack requires a buffer of 32 bytes) nên danh sách commands và permissions_count từ JAR trả về rỗng.
- Lệnh được nhắc trực tiếp trong config.yml và messages.yml: /ajlb viewer (tải dữ liệu cache lên web viewer tại ajlb-viewer.ajg0702.us), /ajLeaderboards update (kiểm tra và tải bản cập nhật plugin), cùng các nhánh lệnh hệ thống reload, export, import, viewer trong messages.yml.
- Quyền được nhắc trực tiếp trong config.yml: ajleaderboards.dontupdate.<board> (được bật qua enable-dontupdate-permission: true để loại trừ người chơi có quyền này khỏi việc cập nhật lên bảng xếp hạng).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương, shop hay menu Chest GUI nào được cấu hình trong ajLeaderboards.
- Các thành phần hiển thị thực tế gồm 2 block Display Entity trong leaderboard-holograms: main (đang tắt, dùng LIME_CONCRETE và LIGHT_GRAY_CONCRETE làm thanh tiến trình) và tu-tien-dual (đang bật tại world spawn, hiển thị 3 slide top Tu Tiên với các lệnh gợi ý /tt, /tt pvp, /tt tongmon).
- Định dạng biển xếp hạng (signs.top.default) sử dụng 4 dòng: #{POSITION}, {NAME}, {VALUE} {VALUENAME}, dòng kẻ ngang; kèm skin mặc định Superman00800 cho vị trí trống.

## 6. Liên Kết Hệ Sinh Thái Plugin
- TuTienCore và PlaceholderAPI: Hologram tu-tien-dual gọi trực tiếp các placeholder của TuTienCore (%tutien_top_canhgioi_*%, %tutien_top_pvp_*%, %tutien_top_tongmon_*%) mà không qua bộ đệm %ajlb_...%.
- FancyHolograms: Qua kiểm tra toàn bộ plugin trong snapshot, không có plugin nào (kể cả FancyHolograms) sử dụng placeholder %ajlb_...%. Thay vào đó, FancyHolograms/holograms.yml đang tự hiển thị các bảng TOP_TranYeuThap, TOP_PhongThan_PvP, TOP_TongMon và bảng Top Cảnh Giới tại spawn cũng bằng placeholder %tutien_top_*%.
- Vault: Bật fetch-prefix-suffix-from-vault: true để lấy prefix/suffix nếu có bảng xếp hạng sử dụng.
- LuckPerms: Tắt register-lp-contexts: false, không đăng ký context xếp hạng cho LuckPerms.
- Floodgate / Bedrock: Có thông báo tương tác riêng cho Bedrock trong phân trang hologram (bedrock-subtitle: Nhấn nút đánh để qua trang).

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc descriptor JAR (unpack requires a buffer of 32 bytes): Cần kiểm tra lại tính toàn vẹn của file ajLeaderboards-2.11.0.jar và xác minh mã nguồn bản tùy biến có module leaderboard-holograms.
- Nguy cơ mất tính năng custom khi cập nhật: enable-updater: true đang được bật trong config.yml; nếu quản trị viên chạy /ajLeaderboards update, bản tải về từ nguồn gốc có thể ghi đè mất module leaderboard-holograms đang dùng cho tu-tien-dual.
- Lãng phí tài nguyên và trùng lặp hologram: Không có plugin nào gọi %ajlb_...%, nhưng plugin vẫn chạy task stat-refresh mỗi 60 giây, sign-update mỗi 1 giây và khởi tạo pool tối đa 70 thread (max-fetching-threads: 70) trên H2. Đồng thời FancyHolograms đã có sẵn các bảng Top Cảnh Giới, Top PvP, Top Tông Môn tại spawn (quanh tọa độ x: -605 đến -591, y: 172, z: -45), gây dư thừa nếu spawn thực tế không tách biệt rõ với tọa độ x: 31.5, y: 62.2, z: -54.5 của ajLeaderboards.
- Tồn đọng cấu hình cũ từ server Prison: Mục leaderboard-holograms.main vẫn còn dữ liệu thế giới Main và placeholder prisoncore_mined_blocks, tuy đã tắt nhưng nên xóa bỏ để sạch cấu hình.
- Hạn chế mở rộng và ngôn ngữ: Đang dùng H2 cục bộ (method: h2) nên không đồng bộ được giữa nhiều máy chủ nếu mở rộng cụm; toàn bộ messages.yml vẫn để tiếng Anh mặc định, chưa Việt hóa đồng bộ với giao diện Tu Tiên.
