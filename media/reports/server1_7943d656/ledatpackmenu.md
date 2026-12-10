# Kênh Báo Cáo Plugin: LeDatPackMenu (server1_7943d656)

- **Mã kênh (Unit ID)**: `ledatpackmenu`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `LeDatPackMenu-1.0.0.jar`
- **Nhóm chức năng**: Quan ly Resource Pack va Giao dien Cai dat (Pack Menu - Client Visuals)
- **Trạng thái**: Đã hoàn tất phân tích đầy đủ 3 file cấu hình hiện có trong plugins/LeDatPackMenu (config.yml, languages/en_US.yml, languages/vi_VN.yml) và đối chiếu chéo với Nexo, GameUI, TAB trên snapshot server1_7943d656. Metadata bên trong file JAR không đọc được do lỗi parser descriptor.

## 1. Vai Trò & Tóm Tắt
LeDatPackMenu (LeDatPackMenu-1.0.0.jar) là plugin tiện ích phía client-visuals chuyên cung cấp Chest GUI, hộp thoại hướng dẫn Dialog và luồng xử lý lệnh /pack để người chơi trên server Tu Tiên chủ động cài đặt và kiểm tra trạng thái Resource Pack "Tu Tiên Cổ Phong" (do Nexo tạo và phân phối qua Hermes). Plugin giúp thay thế việc ép tải pack khi vừa vào server, giảm lỗi kẹt mạng cho máy yếu và liên kết điều hướng sang hệ thống phân tầng đồ họa /dohoa.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong server Tu Tiên MMORPG (Purpur 1.21.11), plugin LeDatPackMenu đóng vai trò cổng cài đặt và quản lý trạng thái Resource Pack ("Tu Tiên Cổ Phong") theo yêu cầu chủ động của người chơi thay vì ép tải ngay lúc đăng nhập. Về mặt gameplay, gói hình ảnh này dùng để hiển thị pháp bảo và thần binh 3D, giao diện Cổ Phong sắc nét, glyph/icon tùy biến, model và vật phẩm custom trên server. Plugin giúp người chơi tự mở menu kiểm tra trạng thái đã cài hay chưa, tải lại khi từ chối hoặc lỗi mạng, đồng thời điều hướng người chơi máy yếu sang lệnh /dohoa để chọn gói Tối Giản nhằm giữ mượt FPS. Plugin này không chứa vật phẩm gameplay, rương quay thưởng, tỷ lệ rơi đồ, thế giới, quái vật hay cửa hàng mua bán.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Cơ chế chống spam và khóa trạng thái tải (config.yml): send-cooldown-seconds = 5 giây giữa các lần thử cài qua /pack; downloading-lock-seconds = 30 giây khóa gửi lại khi trạng thái là ACCEPTED hoặc DOWNLOADED; notify-on-status-change = true để gửi thông báo chat khi tải xong hoặc lỗi.
- Hệ thống phản hồi âm thanh (sounds trong config.yml): bật enabled = true, log-invalid = true, cấu hình sẵn 15 sound cues với category, volume, pitch và cooldown-ms riêng gồm: click (UI_BUTTON_CLICK), open/back/page (ITEM_BOOK_PAGE_TURN), success (BLOCK_AMETHYST_BLOCK_CHIME), error/gui-error/dialog-error (ENTITY_VILLAGER_NO), denied/gui-denied (BLOCK_NOTE_BLOCK_BASS), warning/notify/gui-expired (BLOCK_NOTE_BLOCK_PLING), trong đó gui-click và dialog-click đang đặt là none.
- Giao diện Chest GUI đa trạng thái (gui.pack và gui.nav trong languages/*.yml): hiển thị 4 trạng thái của gói tài nguyên "Tu Tiên Cổ Phong" ("Tu Tien Pack") gồm Chưa cài đặt (install-ready), Đang hoạt động / Đã cài (install-done), Đang tải xuống (install-downloading), Chưa sẵn sàng / Đang khởi động (install-unavailable), kèm các nút điều hướng Quay Lại, Trang Trước, Trang Sau, Đóng, Hướng Dẫn.
- Hộp thoại hướng dẫn Dialog (dialog.help trong languages/*.yml): cung cấp bảng hướng dẫn 3 bước bằng giao diện Dialog (nhấn nút tải ở giữa, chọn Có khi game hỏi xác nhận, và nhắc máy yếu dùng /dohoa chọn Tối Giản ở bản tiếng Việt).
- Hỗ trợ đa ngôn ngữ bằng MiniMessage (en_US.yml và vi_VN.yml): dùng mã màu hex (<#HEX>) và thẻ MiniMessage, không chứa mã màu ký tự đặc biệt cũ.

## 4. Lệnh & Quyền Chính
- /pack: Lệnh được trích dẫn trực tiếp trong vi_VN.yml và en_US.yml để người chơi mở menu hoặc kích hoạt lại việc cài đặt Resource Pack (từ chối hoặc tải lỗi sẽ nhắc gõ /pack).
- Lệnh reload (suy luận từ khóa reload-success trong languages/*.yml): Tải lại cấu hình plugin LeDatPackMenu. Tên lệnh chính xác và quyền admin không trích xuất được do descriptor JAR lỗi.
- /dohoa (lệnh liên kết ngoài plugin): Được nhắc trực tiếp trong lore nút install-ready và dialog.help của vi_VN.yml để người chơi chỉnh mức đồ họa (ví dụ: Tối Giản cho máy yếu), gắn với Nexo multipack.yml và TuTienCore.
- Metadata lệnh và quyền trong LeDatPackMenu-1.0.0.jar không đọc được (jar_descriptor trả về commands: {}, permissions_count: 0, lỗi: unpack requires a buffer of 32 bytes). Dựa vào khóa player-only và no-permission trong languages/*.yml, plugin có phân biệt lệnh chỉ dành cho người chơi và kiểm tra permission.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm, rương, tỷ lệ, thế giới, quái vật, shop: Không áp dụng. LeDatPackMenu không định nghĩa bất kỳ vật phẩm gameplay, hòm/rương, tỷ lệ gacha, thế giới, quái vật hay cửa hàng nào.
- Menu chính - Chest GUI (gui.pack): Tiêu đề tiếng Việt là "TU TIÊN - Gói Hình Ảnh" (bản gốc dùng ký tự phân tách ở giữa), tiêu đề tiếng Anh là "Resource Pack". Chứa nút trạng thái ở giữa với 4 biến thể: install-ready ("Tải Gói Tài Nguyên" - Chưa cài đặt, gói "Tu Tiên Cổ Phong", liệt kê quyền lợi hiện pháp bảo và thần binh 3D, giao diện Cổ Phong, chỉnh mức qua /dohoa), install-done ("Đã Cài Tài Nguyên" - Đang hoạt động, sẵn sàng hiển thị 3D), install-downloading ("Đang Tải Gói" - Đang tải xuống), install-unavailable ("Đang Khởi Động" - Chưa sẵn sàng, máy chủ gói hình ảnh đang khởi động).
- Các nút điều hướng chuẩn (gui.nav): back (Quay Lại / Back), prev (Trang Trước / Previous Page, hỗ trợ biến {page}), next (Trang Sau / Next Page, hỗ trợ biến {page}), close (Đóng / Close), help (Hướng Dẫn / Help - mở dialog hướng dẫn). Lưu ý slot cụ thể và Material của các nút không có trong YAML.
- Dialog Hướng dẫn (dialog.help): Tiêu đề "Hướng Dẫn Cài Gói Hình Ảnh" (tiếng Anh: "Resource Pack Guide"), nội dung 3 dòng hướng dẫn bấm nút Tải Gói Tài Nguyên ở giữa, chọn Có khi game hỏi xác nhận, và bản tiếng Việt nhắc dùng /dohoa chọn Tối Giản nếu máy yếu.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Nexo (plugins/Nexo/settings.yml): Nexo đóng vai trò tạo pack (plugins/Nexo/pack/pack.zip) và host qua HERMES (hermes.nexomc.com), nhưng cấu hình dispatch.send_pre_join: false, dispatch.send_on_join: false, dispatch.send_on_reload: false, mandatory: false. Vì Nexo không tự động gửi pack khi vào server, LeDatPackMenu đảm nhận luồng giao diện và lệnh /pack để người chơi tự chủ động tải.
- Nexo Multipack và TuTienCore (plugins/Nexo/multipack.yml): Chú thích cấu hình ghi nhận cơ chế chọn 3 mức gói đồ họa qua lệnh /dohoa và TuTienCore (PlayerGraphicsPackService): TOI_GIAN (khoảng 8.7 MB, chỉ base pack), TRUNG_BINH (khoảng 11.5 MB, thêm tutien_hud và tutien_ultra_fx), MANH (mặc định, khoảng 14.4 MB, thêm tutien_hud, tutien_dialogs, tutien_ultra_fx). LeDatPackMenu hướng dẫn người chơi chuyển sang /dohoa khi cần giảm cấu hình đồ họa.
- Placeholder %ledatpack_loaded% và TAB: Chú thích trong Nexo/multipack.yml đề cập đồng bộ fallback scoreboard theo biến %ledatpack_loaded%=false trong plugins/TAB/config.yml, tuy nhiên khi kiểm tra thực tế file trong plugins/TAB hiện không tìm thấy chuỗi ledatpack.
- GameUI (plugins/GameUI/config.yml): GameUI được thiết lập theo hướng bàn giao/không tự gửi pack nếu đã có plugin khác gửi.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Không đọc được descriptor của JAR (LeDatPackMenu-1.0.0.jar): Quá trình trích xuất báo lỗi "unpack requires a buffer of 32 bytes" với descriptor_type: null, nên không thể xác minh tĩnh danh sách lệnh đầy đủ, alias, permission node, depend/softdepend hay phiên bản API bên trong JAR. Cần kiểm tra trực tiếp file plugin.yml hoặc paper-plugin.yml từ bản build gốc hoặc runtime server.
- Cấu hình GUI thiếu tách bạch (nghi vấn hardcode layout): Trong thư mục plugins/LeDatPackMenu chỉ có config.yml và 2 file ngôn ngữ. Không có file định nghĩa số dòng GUI, vị trí slot, Material hay CustomModelData cho các nút nav và nút install-*. Các thông số bố cục này nhiều khả năng đang được viết cứng trong mã Java, gây khó khăn khi muốn đổi giao diện hoặc thêm nút mới mà không sửa code.
- Thiếu khóa chọn ngôn ngữ mặc định trong config.yml: Dù tồn tại cả en_US.yml và vi_VN.yml, config.yml (29 dòng) không có trường cấu hình ngôn ngữ mặc định hay chế độ ưu tiên Chest so với Dialog.
- Bất đồng bộ nội dung giữa vi_VN.yml và en_US.yml: Bản vi_VN.yml có thông tin về gói "Tu Tiên Cổ Phong", pháp bảo/thần binh 3D và hướng dẫn gõ /dohoa chọn "Tối Giản" cho máy yếu, nhưng bản en_US.yml chỉ ghi chung chung "Tu Tien Pack" và không hề nhắc tới lệnh /dohoa.
- Tham chiếu placeholder %ledatpack_loaded% chưa khớp trong TAB: Chú thích tại plugins/Nexo/multipack.yml ghi đồng bộ fallback scoreboard với %ledatpack_loaded%=false ở plugins/TAB/config.yml, nhưng kiểm tra thực tế thư mục plugins/TAB không có chuỗi ledatpack. Cần rà soát lại nếu server dự định ẩn/hiện ký tự hoặc giao diện phụ thuộc trạng thái đã tải pack.
- Rủi ro khi chưa tách rời thương hiệu tác giả và chuẩn hóa đa giao diện: Tên plugin, gói JAR và dữ liệu vẫn mang tiền tố tác giả cũ (LeDatPackMenu), chưa có Admin GUI chỉnh sửa thông số/gói trực tiếp trong game và chưa có cấu hình chọn UI mode (CHEST/DIALOG/AUTO) rõ ràng trong config.yml.
