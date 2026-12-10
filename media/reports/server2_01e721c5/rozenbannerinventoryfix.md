# Kênh Báo Cáo Plugin: RozenBannerInventoryFix (server2_01e721c5)

- **Mã kênh (Unit ID)**: `rozenbannerinventoryfix`
- **Loại**: `jar_only` | **JAR**: `RozenBannerInventoryFix-1.0.0.jar`
- **Nhóm chức năng**: Vá lỗi / Micro-plugin sửa lỗi giao diện túi đồ (jar_only, thiếu descriptor và config)
- **Trạng thái**: Không thể kiểm chứng sâu (Chỉ có file JAR 6,661 bytes, không có thư mục cấu hình, lỗi đọc descriptor JAR)

## 1. Vai Trò & Tóm Tắt
RozenBannerInventoryFix trên server server2_01e721c5 (Purpur 1.21.11-170-4ca6916, MC 1.21.11) hiện được ghi nhận ở trạng thái jar_only với tệp plugins/RozenBannerInventoryFix-1.0.0.jar dung lượng 6,661 bytes, không có thư mục cấu hình riêng và chưa đọc được plugin.yml/paper-plugin.yml do lỗi trích xuất "unpack requires a buffer of 32 bytes". Đây nhiều khả năng là plugin vá lỗi cục bộ (hotfix) thuộc nhóm Rozen nhằm xử lý vấn đề túi đồ liên quan đến tính năng Banner/Tôn Hồn Phiên.

## 2. Dùng Cho Việc Gì Trong Gameplay
Dữ liệu snapshot hiện tại chỉ ghi nhận duy nhất tệp plugins/RozenBannerInventoryFix-1.0.0.jar (6,661 bytes) và không có file cấu hình hay metadata JAR, nên không thể xác nhận chính xác 100% logic bên trong plugin. Suy luận từ tên gọi (RozenBannerInventoryFix), kích thước rất nhỏ (6,661 bytes) và ngữ cảnh server TuTien Skyblock (nơi RozenMenu và TuTienHonPhien cùng vận hành hệ thống "banner" / "soul-banner" Tôn Hồn Phiên gắn với thao tác túi đồ và offhand), đây nhiều khả năng là một micro-plugin vá lỗi (hotfix) xử lý sự cố đồng bộ, click hoặc hiển thị vật phẩm/menu Banner trong túi đồ người chơi trên Purpur 1.21.11. Cần kiểm tra trực tiếp mã nguồn hoặc bytecode của JAR trên server để xác thực hành vi cụ thể.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Plugin tồn tại ở dạng jar_only: chỉ ghi nhận tệp plugins/RozenBannerInventoryFix-1.0.0.jar có dung lượng 6,661 bytes trong snapshot server2_01e721c5.
- Không có thư mục dữ liệu/cấu hình (dir_report: null, config_excerpts: {}, special_summary: {}): thư mục /root/omnisamp/is7mc_audit/snapshots/server2_01e721c5/plugins/RozenBannerInventoryFix không tồn tại.
- Thông tin descriptor của file JAR chưa trích xuất được: name, version, main, description, authors, depend, softdepend đều trả về null/rỗng kèm thông báo lỗi "unpack requires a buffer of 32 bytes".

## 4. Lệnh & Quyền Chính
- Không có dữ liệu lệnh và quyền hạn trong snapshot: trường jar_descriptor.commands rỗng ({}), permissions_count bằng 0, descriptor_type/main/depend/softdepend đều null do lỗi đọc file JAR ("unpack requires a buffer of 32 bytes").
- Không có thư mục cấu hình plugins/RozenBannerInventoryFix để đối chiếu lệnh hoặc quyền bổ sung.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm, rương, tỷ lệ, menu, thế giới, quái vật, cửa hàng riêng của RozenBannerInventoryFix: không có dữ liệu nào trong plugin này vì là jar_only và config_excerpts rỗng.
- Tham chiếu hệ thống Banner/Tôn Hồn Phiên ở plugin liên kết để đối chiếu (thuộc TuTienHonPhien và RozenMenu, không phải do RozenBannerInventoryFix cấu hình): vật phẩm TON_HON_PHIEN (hotbar-slot 5), menu "Tôn Hồn Phiên" (layouts.soul-banner 6 hàng trong RozenMenu/config.yml) và plugins/TuTienHonPhien/gui/banner.yml.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Không tìm thấy tham chiếu trực tiếp tới chuỗi "RozenBannerInventoryFix" trong bất kỳ file cấu hình plugin nào khác của snapshot server2_01e721c5.
- Hệ sinh thái Rozen cùng server: trong snapshot có RozenMenu-1.0.0.jar, RozenDungeon-1.0.0-SNAPSHOT.jar, RozenBossHitbox-1.0.0.jar, RozenPackGuard-1.0.0.jar cùng hai thư mục thiếu JAR là RozenUI và RozenCaptcha.
- Ngữ cảnh "Banner" quan sát thấy ở các plugin lân cận (suy luận liên quan, chưa xác minh trong bytecode): plugins/RozenMenu/config.yml có cấu hình pack-fallback.layouts.soul-banner (tiêu đề "Tôn Hồn Phiên") và text-templates.banner / banner-modes; plugins/TuTienHonPhien/config.yml và gui/banner.yml quản lý vật phẩm TON_HON_PHIEN (đặt ở hotbar-slot 5 hoặc tay phụ offhand, mở giao diện bằng chuột trái/phải trong túi đồ).

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Mù thông tin bytecode và descriptor: lỗi "unpack requires a buffer of 32 bytes" khiến audit tool không đọc được plugin.yml hay paper-plugin.yml (lỗi này cũng xuất hiện trên nhiều JAR khác trong snapshot_index.json như ProtocolLib.jar, RozenBossHitbox-1.0.0.jar, RozenPackGuard-1.0.0.jar, TuTienHonPhien-1.0.0.jar). Cần tải trực tiếp RozenBannerInventoryFix-1.0.0.jar và giải nén/dịch ngược (javap/CFR) để xác minh class chính, event listener và phiên bản API.
- Thiếu khả năng cấu hình ngoài (zero-config): kích thước 6,661 bytes và không có thư mục plugins/RozenBannerInventoryFix cho thấy logic và tham số (nếu có) nhiều khả năng bị hardcode hoàn toàn trong Java, không thể bật/tắt tính năng hay điều chỉnh mà không biên dịch lại JAR.
- Rủi ro tương thích Purpur 1.21.11 và xung đột event túi đồ: nếu plugin lắng nghe InventoryClickEvent, InventoryDragEvent hoặc dùng packet để sửa lỗi Banner/Tôn Hồn Phiên mà không kiểm tra kỹ phiên bản 1.21.11 hoặc ưu tiên event (EventPriority), nó có thể chặn nhầm thao tác trong túi đồ hoặc xung đột với RozenMenu/TuTienHonPhien khi nâng cấp server hoặc chuyển sang Folia.
- Bảo mật dữ liệu nhạy cảm: không phát hiện mật khẩu, token hay thông tin nhạy cảm nào trong dữ liệu snapshot của plugin này. Cần bổ sung kiểm tra console log lúc server khởi động (latest.log) để xác nhận plugin có nạp thành công và không báo lỗi hay khong.
