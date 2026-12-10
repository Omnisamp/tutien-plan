# Kênh Báo Cáo Plugin: LeDatAutoCommand (server1_7943d656)

- **Mã kênh (Unit ID)**: `ledatautocommand`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `LeDatAutoCommand-1.2.0.jar`
- **Nhóm chức năng**: Quản trị hệ thống, Tự động hóa lệnh và Khởi động lại máy chủ (Scheduler & Auto-Restart)
- **Trạng thái**: Đã cài đặt nhưng KHÔNG hoạt động tự động trong thực tế (schedules đang rỗng {} và daily-restart đang tắt enabled: false). Đồng thời file JAR bị lỗi khi trích xuất descriptor trong quá trình audit.

## 1. Vai Trò & Tóm Tắt
LeDatAutoCommand (phiên bản 1.2.0 trong LeDatAutoCommand-1.2.0.jar) là plugin nội bộ chuyên trách lập lịch chạy lệnh console tự động (CRON, DAILY, WEEKLY, INTERVAL) và điều phối khởi động lại máy chủ có đếm ngược an toàn (Auto-Restart). Hiện tại trên server1_7943d656, plugin đã được cài đặt và Việt hóa đầy đủ thông báo, nhưng thực tế đang ở trạng thái "ngủ đông" vì danh sách schedule đang rỗng và kế hoạch restart định kỳ daily-restart đang bị tắt.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong gameplay của server Tu Tiên MMORPG, plugin LeDatAutoCommand đóng vai trò hạ tầng vận hành hậu trường nhằm hai mục đích chính: (1) Tự động hóa các lệnh hệ thống theo lịch định kỳ (như mở/đóng sự kiện, reset trạng thái PvP khu vực, bảo trì hoặc phát thông báo) để đảm bảo nhịp độ hoạt động của máy chủ không phụ thuộc vào việc admin trực tuyến; (2) Quản lý quy trình khởi động lại máy chủ an toàn (auto-restart) với cảnh báo đa kênh (chat, title, actionbar, âm thanh, thanh đếm ngược trực quan ở 10 giây cuối), giúp người chơi Tu Tiên có thời gian hoàn tất giao dịch, luyện khí, phó bản hoặc chiến đấu trước khi server lưu dữ liệu ('save-all flush') và tắt. Tuy nhiên, ở thời điểm snapshot hiện tại, cả hai chức năng này đều không hoạt động tự động do schedules đang để trống và daily-restart đang bị tắt.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Kiến trúc thực thi: Sử dụng một async heartbeat chung với chu kỳ 1s (due-grace: 5s) để quét toàn bộ schedule và restart plan, tránh tạo task lặp riêng cho từng người chơi hoặc từng plan. Múi giờ mặc định là Asia/Ho_Chi_Minh.
- Giới hạn an toàn (performance): Tối đa 256 schedules, 32 restart plans, 32 lệnh mỗi job, độ dài lệnh tối đa 512 ký tự, min-interval 5s, max-interval 365d, max-command-delay 24h.
- Lưu trữ trạng thái (state.yml): Lưu bất đồng bộ, gộp ghi và thay thế nguyên tử (atomic replace) các mốc last-planned và last-executed. Có cơ chế fail-closed với state-flush-timeout 5s (không thực hiện hành động restart/shutdown cuối nếu chưa ghi xong state.yml) và final-action-watchdog 30s để cảnh báo nếu máy chủ không dừng lại sau khi gửi lệnh restart.
- Lịch trình lệnh (schedules): Hỗ trợ 4 loại trigger (INTERVAL, DAILY, WEEKLY, CRON), chính sách xử lý lỡ hẹn (missed-run: SKIP, catch-up-limit), chống chạy chồng chéo (overlap-policy: SKIP) và delay cho từng lệnh. Tuy nhiên, trong config.yml hiện tại mục schedules đang để trống (schedules: {}), chỉ có 2 ví dụ được comment là every-20-minutes (CRON) và weekly-maintenance (WEEKLY).
- Kế hoạch tự động khởi động lại (restart-plans): Cấu hình duy nhất một plan tên daily-restart nhưng đang TẮT (enabled: false). Nếu bật, plan này kích hoạt theo lịch WEEKLY vào 04:00 sáng Thứ Hai, Thứ Tư, Thứ Sáu (MONDAY-04:00;WEDNESDAY-04:00;FRIDAY-04:00), missed-run policy là SKIP, dùng mode API_RESTART (dự phòng restart-command là 'restart').
- Chính sách người chơi khi restart (player-policy): Đang đặt mode ALWAYS. Có sẵn các tham số dự phòng cho chế độ đợi server trống (empty-check-interval: 30s, waiting-announcement-interval: 5m, max-postpone: 30m, on-max-postpone: RESTART, fast-track-if-empty: false, recheck-before-final-action: true).
- Đếm ngược và thông báo restart: Thời gian countdown là 60m với 20 mốc cảnh báo (60m, 55m, 50m, 45m, 40m, 35m, 30m, 25m, 20m, 15m, 10m, 5m, 1m, 30s, 10s, 5s, 4s, 3s, 2s, 1s). Bật đủ 4 kênh chat, actionbar, title, sound. Mục live đếm ngược mượt bắt đầu từ 10s cuối (interval 1s, title từ 10s, sound từ 5s, thanh tiến trình rộng 12 ký tự) với 3 cấp độ normal, urgent, critical.
- Lệnh chuẩn bị trước khi restart (pre-commands): Chạy 'save-all flush' ở delay 0s, abort-on-pre-command-failure: false, final-delay: 2s trước khi đóng máy chủ.
- Bản địa hóa thông báo (messages.yml): Đã Việt hóa đầy đủ theo định dạng MiniMessage kèm mã màu hex, phân chia rõ các pha restart (starting, countdown, waiting-empty, pre-commands, final-delay, persisting, executing) và các lý do hủy/thất bại.
- Trạng thái thực tế (state.yml): Ghi nhận dữ liệu lịch sử của schedule tên 'gaia-revert-pvp' (last-planned: 2026-08-29T05:35:48.539268893Z, last-executed: 2026-08-29T05:35:48.610971179Z) và restart plan 'daily-restart' (last-planned: 2026-08-29T03:35:48.540593600Z, chưa có last-executed).

## 4. Lệnh & Quyền Chính
- /autocommand help - Xem danh sách lệnh hỗ trợ của plugin (hiển thị trong messages.yml).
- /autocommand list [page] - Xem danh sách các schedule lệnh và trạng thái, loại trigger, thời điểm chạy tiếp theo.
- /autocommand info <id> - Xem chi tiết cấu hình schedule (status, trigger, timezone, missed, overlap, commands, last_planned, last_executed, next).
- /autocommand run <id> - Chạy thủ công một schedule ngay lập tức (bị từ chối nếu schedule đó đang chạy để tránh overlap).
- /autocommand enable <id> / /autocommand disable <id> - Bật hoặc tắt schedule theo trạng thái runtime.
- /autocommand reload - Kiểm tra tính hợp lệ và tải lại config.yml cùng messages.yml (giữ nguyên runtime cũ nếu reload thất bại; nếu đổi state.file thì bắt buộc restart server).
- /autocommand restart help - Xem hướng dẫn các lệnh quản lý auto-restart.
- /autocommand restart list [page] - Xem danh sách các restart plan.
- /autocommand restart info <id> - Xem thông tin chi tiết của một restart plan (chế độ, trigger, player_policy, countdown, lịch sử).
- /autocommand restart status - Xem trạng thái phiên restart đang hoạt động (plan, phase, thời gian còn lại, mode, manual).
- /autocommand restart run <id> - Khởi chạy một restart plan theo đúng countdown và player-policy đã cấu hình.
- /autocommand restart now <id> - Bỏ qua countdown và giai đoạn chờ người chơi, nhưng vẫn giữ bước chạy pre-commands (save-all flush) và ghi bền vững state.yml.
- /autocommand restart cancel - Hủy phiên restart đang đếm ngược hoặc đang chờ.
- /autocommand restart enable <id> / /autocommand restart disable <id> - Bật hoặc tắt một restart plan (ví dụ: /autocommand restart enable daily-restart).
- Permission nodes: Không xác định được danh sách permission cụ thể từ file JAR do quá trình đọc jar_descriptor bị lỗi ("unpack requires a buffer of 32 bytes", permissions_count: 0), và trong 3 file .yml chỉ có thông báo từ chối quyền (no-permission) chứ không khai báo tên node quyền.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm, rương quà (crates), tỷ lệ, shop, quái vật: Không có trong dữ liệu cấu hình của LeDatAutoCommand (đây là plugin hệ thống chạy lệnh và restart).
- Thế giới (worlds): Không khai báo tên thế giới cụ thể trong config.yml. Chỉ ghi nhận tên schedule cũ 'gaia-revert-pvp' trong state.yml (không đủ dữ liệu để khẳng định đây là tên thế giới, vùng WorldGuard hay tên boss).
- Menu và giao diện người dùng: Không có Chest GUI hay Dialog menu. Giao diện tương tác chỉ gồm văn bản chat (MiniMessage) cho admin qua lệnh /autocommand và hệ thống cảnh báo restart cho người chơi qua Chat, ActionBar (có thanh tiến trình rộng 12 ký tự {bar} và {percent}%), Title/Subtitle tùy biến theo mốc thời gian (3600s, 300s, 60s, 30s, 10s, 5s..1s) và Sound.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Paper / Purpur Server API: Sử dụng mode API_RESTART để gọi cơ chế restart của server và chạy lệnh console 'save-all flush' trong giai đoạn pre-commands. Không thấy cơ chế hook API riêng với các plugin gameplay khác trong 3 file cấu hình.
- Hoạt động theo kiến trúc độc lập (Standalone): Không khai báo depend hay softdepend trong dữ liệu trích xuất (do lỗi đọc JAR), không tìm thấy tham chiếu từ các plugin khác trong snapshot server1_7943d656 tới LeDatAutoCommand hoặc gaia-revert-pvp.
- Gợi ý liên kết vận hành từ state.yml: Mục 'gaia-revert-pvp' từng tồn tại trong state.yml cho thấy trước đây plugin có thể đã được dùng để điều phối lệnh liên quan đến cơ chế PvP hoặc sự kiện tên 'gaia' (ví dụ qua WorldGuard hoặc plugin PvP/Boss), nhưng hiện cấu hình schedule này không còn trong config.yml.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Rủi ro vận hành - Không có lịch auto-restart hoạt động: Plan 'daily-restart' đang đặt enabled: false và mục 'schedules' đang rỗng ({}). Server Tu Tiên MMORPG chạy liên tục mà không có restart định kỳ để giải phóng bộ nhớ, dọn thực thể hoặc chạy tác vụ bảo trì sẽ dễ bị giảm TPS/MSPT hoặc tràn RAM theo thời gian.
- Dữ liệu mồ côi (orphaned state) trong state.yml: Schedule 'gaia-revert-pvp' vẫn nằm trong state.yml với mốc chạy ngày 2026-08-29 nhưng không còn tồn tại trong config.yml. Cần kiểm tra xem cơ chế hoàn tác PvP của sự kiện 'gaia' đã được chuyển sang plugin/Skript khác hay bị bỏ quên xóa nhầm trong quá trình chỉnh sửa config.
- Tham số abort-on-pre-command-failure đang để false: Nếu lệnh chuẩn bị 'save-all flush' bị lỗi hoặc thất bại khi restart, server vẫn tiếp tục quy trình khởi động lại sau final-delay 2s. Đối với server RPG có nhiều dữ liệu người chơi (tu vi, túi đồ, trang bị), nên cân nhắc rủi ro mất dữ liệu nếu save không thành công, dù plugin đã có cơ chế recheck-before-final-action và flush state.yml.
- Chính sách player-policy đang để ALWAYS: Khi 'daily-restart' được bật lại, server sẽ khởi động lại vào 04:00 sáng Thứ 2, Thứ 4, Thứ 6 bất kể có người chơi hay không. Với mode API_RESTART, cần kiểm tra kỹ script khởi động của panel/host (như lưu ý trong config.yml) để tránh tình trạng server tắt hẳn mà không tự bật lại được, dù đã có final-action-watchdog 30s.
- Lỗi đọc metadata file JAR trong quá trình audit: LeDatAutoCommand-1.2.0.jar trả về lỗi "unpack requires a buffer of 32 bytes" khi quét descriptor (plugin.yml/paper-plugin.yml). Cần kiểm tra lại tính toàn vẹn của file JAR trên máy chủ (có thể bị hỏng block zip, đóng gói lệch chuẩn hoặc bị obfuscate/bảo vệ header) để đảm bảo không gây lỗi khi tải hoặc nâng cấp server.
- Nhận diện thương hiệu và chuẩn hóa (nếu đưa vào hệ thống OmniSMP): Tên plugin, gói và cấu trúc lệnh còn mang nhãn hiệu cũ 'LeDatAutoCommand' và nguồn gốc tiếng Việt trong messages.yml. Nếu chuyển đổi sang chuẩn OmniSMP theo quy chuẩn hệ thống, cần rebrand, tách biệt thương hiệu cũ và chuẩn hóa ngôn ngữ cũng như hỗ trợ config đầy đủ hơn.
