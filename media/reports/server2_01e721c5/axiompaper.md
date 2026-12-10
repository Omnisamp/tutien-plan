# Kênh Báo Cáo Plugin: AxiomPaper (server2_01e721c5)

- **Mã kênh (Unit ID)**: `axiompaper`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `AxiomPaperPlugin-6.0.1-for-MC1.21.11.jar`
- **Nhóm chức năng**: Xây dựng, kiến trúc và công cụ quản trị server (Builder / World Editing Server Bridge)
- **Trạng thái**: Đã cài đặt với cấu hình mặc định (1 file config.yml, chưa tùy biến cho môi trường vận hành thực tế).

## 1. Vai Trò & Tóm Tắt
AxiomPaper (bản 6.0.1 cho MC 1.21.11) là plugin hỗ trợ kết nối và kiểm soát mod xây dựng Axiom trên server Purpur 1.21.11. Hiện tại toàn bộ file plugins/AxiomPaper/config.yml đang giữ nguyên cấu hình mặc định, chưa tùy chỉnh giới hạn thế giới, tốc độ xử lý chunk hay phân quyền riêng cho đội ngũ Builder.

## 2. Dùng Cho Việc Gì Trong Gameplay
AxiomPaper là plugin cầu nối phía server cho mod xây dựng Axiom phía client trên nền tảng Purpur 1.21.11. Plugin này không phải tính năng cho người chơi thường trong gameplay Tu Tiên Skyblock, mà phục vụ đội ngũ Admin và Builder thiết kế map, xây dựng đảo mẫu, khu vực sự kiện, spawn hoặc cảnh quan tu tiên nhanh chóng ngay trong game thông qua bộ công cụ Axiom. Trong dữ liệu thực tế, các tính năng mang tính chia sẻ cộng đồng như blueprint-sharing, allow-annotations và send-markers đều đang tắt, cho thấy mục đích sử dụng chủ yếu là công cụ nội bộ cho nhân sự vận hành.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Phiên bản cài đặt: AxiomPaperPlugin-6.0.1-for-MC1.21.11.jar (7418387 bytes), chỉ có 1 file cấu hình duy nhất là plugins/AxiomPaper/config.yml (2589 bytes).
- Giới hạn tải và cập nhật chunk: max-chunk-sends-per-tick: 0 (không giới hạn), max-chunk-relights-per-tick: 0 (không giới hạn), max-chunk-load-distance: 256 chunk, infinite-reach-limit: 256.
- Dịch chuyển và chia sẻ bản thiết kế: allow-teleport-between-worlds: true (cho phép dịch chuyển giữa các thế giới qua giao diện views của Axiom), blueprint-sharing: false (tắt tính năng chia sẻ blueprint qua server).
- Bảo mật gói tin và kiểm tra phiên bản: allow-large-chunk-data-request: false, allow-large-payload-for-all-packets: false, max-block-buffer-packet-size: 0x100000 (1MB), incompatible-data-version: "warn", unsupported-axiom-version: "warn" (chỉ cảnh báo và tắt Axiom, không kick).
- Giới hạn thế giới, khối và thực thể: whitelist-world-regex: "" (để trống), blacklist-world-regex: "" (để trống), disallowed-blocks: [] (trống), whitelist-entities: [] (trống), blacklist-entities: [] (trống), disable-entity-sanitization: false (vẫn giữ kiểm tra dữ liệu thực thể).
- Tính năng phụ trợ và ghi nhật ký: send-markers: false, allow-annotations: false, block-buffer-rate-limit: 0 (dùng mặc định), log-large-block-buffer-changes: false, log-core-protect-changes: true, kèm nhóm limits.example với block-buffer-rate-limit: 20.

## 4. Lệnh & Quyền Chính
- Lưu ý dữ liệu trích xuất: jar_descriptor của file AxiomPaperPlugin-6.0.1-for-MC1.21.11.jar bị lỗi đọc (unpack requires a buffer of 32 bytes), do đó danh sách lệnh và quyền gốc trong plugin.yml hoặc paper-plugin.yml không được giải mã từ file JAR trong snapshot.
- Quyền được khai báo trực tiếp trong plugins/AxiomPaper/config.yml: axiomlimits.example (mục cấu hình mẫu trong limits.example, đặt block-buffer-rate-limit: 20).
- Không tìm thấy tham chiếu quyền axiom trong các file cấu hình của LuckPerms hoặc các plugin khác trong snapshot server2_01e721c5.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm tùy chỉnh, rương phần thưởng, tỷ lệ rơi đồ, menu GUI, quái vật, shop hay tên thế giới cụ thể nào được khai báo trong plugins/AxiomPaper/config.yml.
- Các danh sách lọc trong cấu hình đều đang để rỗng: disallowed-blocks: [], whitelist-entities: [], blacklist-entities: [], whitelist-world-regex: "", blacklist-world-regex: "".

## 6. Liên Kết Hệ Sinh Thái Plugin
- CoreProtect (không có mặt trong snapshot): config.yml bật log-core-protect-changes: true để ghi nhận thay đổi block từ Axiom vào CoreProtect nếu có cài đặt, nhưng trong thư mục plugins/ của server2_01e721c5 không thấy plugin CoreProtect.
- LuckPerms, SuperiorSkyblock2, WorldGuard: các plugin này có mặt trong plugins/ của server2_01e721c5, nhưng tìm kiếm toàn bộ snapshot không ghi nhận cấu hình hay quyền nào liên kết trực tiếp với AxiomPaper.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu dữ liệu descriptor trong JAR: quá trình trích xuất jar_descriptor gặp lỗi "unpack requires a buffer of 32 bytes" nên không đọc được danh sách lệnh và permission khai báo trong file JAR. Cần kiểm tra thủ công trên server hoặc bằng công cụ giải nén JAR chuẩn nếu cần đối soát quyền chi tiết.
- Không giới hạn tốc độ gửi và tính ánh sáng chunk: max-chunk-sends-per-tick: 0 và max-chunk-relights-per-tick: 0 có thể khiến server bị tụt TPS hoặc gây nghẽn mạng khi Builder thao tác sửa vùng lớn trên Purpur.
- Bỏ trống quy tắc lọc thế giới: cả whitelist-world-regex và blacklist-world-regex đều là chuỗi rỗng "", kết hợp với allow-teleport-between-worlds: true và max-chunk-load-distance: 256. Nếu tài khoản có quyền Axiom bị nhầm lẫn hoặc lộ quyền, người đó có thể chỉnh sửa cả thế giới đảo SuperiorSkyblock2 của người chơi. Nên đặt blacklist-world-regex hoặc whitelist-world-regex chỉ cho phép thế giới xây dựng riêng.
- Thiếu nhật ký hoàn tác và giám sát thay đổi lớn: log-core-protect-changes: true đang bật nhưng server2_01e721c5 không có plugin CoreProtect trong thư mục plugins/, trong khi log-large-block-buffer-changes lại đặt false. Mọi thao tác đặt hoặc xóa hàng loạt bằng Axiom sẽ không có nhật ký để truy vết hoặc rollback.
- Chưa cấu hình nhóm giới hạn riêng: mục limits mới chỉ có nhóm mẫu example (axiomlimits.example), chưa được điều chỉnh theo từng cấp bậc Admin hay Builder của server.
