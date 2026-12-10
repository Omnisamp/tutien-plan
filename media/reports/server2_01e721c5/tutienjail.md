# Kênh Báo Cáo Plugin: TuTienJail (server2_01e721c5)

- **Mã kênh (Unit ID)**: `tutienjail`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `TuTienJail.jar`
- **Nhóm chức năng**: Quản lý vi phạm và Giam giữ (Jail / Prison)
- **Trạng thái**: Thiếu metadata JAR (lỗi unpack requires a buffer of 32 bytes); cấu hình YAML đầy đủ nhưng phát hiện lệch tọa độ giữa Jail/NPC và Warp/WorldGuard region ngucmoncuong.

## 1. Vai Trò & Tóm Tắt
Plugin tùy biến quản lý tù nhân (Ngục Phong Linh) cho hệ thống Tu Tiên, kết hợp phong ấn sức mạnh, chặn lệnh tu luyện/MMO và cung cấp GUI chuộc tù bằng Cổ Thạch tại NPC Quản Ngục ở spawn.

## 2. Dùng Cho Việc Gì Trong Gameplay
TuTienJail là plugin xử phạt và phong ấn sức mạnh dành riêng cho tù nhân trên server TuTien Skyblock. Thay vì chỉ nhốt người chơi trong khu vực tù của Essentials, plugin gắn nhãn [Tù nhân], chặn toàn bộ 17 lệnh tu luyện, đột phá, ngự kiếm và kỹ năng MMOCore/MMOItems/tiện ích (fly, heal, god), đồng thời đưa chỉ số chiến đấu về mức bị phong ấn (theo mô tả trong GUI: Máu 100, Phòng thủ 0, Tấn công tối đa 5). Người chơi có thể nói chuyện với NPC Quản Ngục tại thế giới spawn (-36.5, 32.0, -248.5) để mở giao diện Ngục Phong Linh, xem thời gian án còn lại và nộp Cổ Thạch (mức cơ bản 10 Cổ Thạch mỗi giờ) để chuộc thân, khôi phục lại sức mạnh và thoát tù.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Nhà tù mục tiêu (prison): ngucmoncuong (plugins/TuTienJail/config.yml).
- Phí chuộc tù theo giờ (coins-per-hour): 10 (hiển thị trên giao diện là 10 Cổ Thạch / giờ).
- Nhãn hiển thị tù nhân (tag): '&8[&cTù nhân&8] &r' (hiển thị [Tù nhân] màu đỏ).
- Tương tác NPC (npc.enabled: true): world spawn, tọa độ x: -36.5, y: 32.0, z: -248.5, bán kính tương tác radius: 5.0.
- Chặn lệnh tu tiên, kỹ năng MMO và tiện ích (blocked-commands): 17 lệnh gồm nhóm kỹ năng/MMO (skill, skills, cast, mmoitems, mi, mmocore, class), nhóm tu tiên (tutienclass, dotpha, tutien, thienkiep, ngukiem, flysword, tuluyen) và nhóm hỗ trợ (fly, heal, god).
- Giao diện chuộc tù (plugins/TuTienJail/gui.yml): tiêu đề 'Ngục Phong Linh', hiển thị thời gian còn lại ({minutes} phút), giá chuộc ({price} Cổ Thạch), mức phí ({hourly_rate} Cổ Thạch / giờ) cùng nút xác nhận thanh toán hoặc đóng menu. Ghi chú cấu hình khẳng định giá và thời gian còn lại được tính từ logic nội bộ của plugin, gui.yml chỉ chứa phần chữ hiển thị.

## 4. Lệnh & Quyền Chính
- Metadata lệnh và quyền trong TuTienJail.jar không trích xuất được do lỗi đọc descriptor (unpack requires a buffer of 32 bytes, descriptor_type: null, commands: {}, permissions_count: 0).
- Lệnh mở menu liên kết từ NPC FancyNpcs NgucMonCuong_QuanNguc: /ngucmoncuong (thực thi dưới quyền người chơi khi tương tác NPC).
- 17 lệnh bị chặn trong plugins/TuTienJail/config.yml (blocked-commands): skill, skills, cast, mmoitems, mi, mmocore, class, tutienclass, dotpha, tutien, thienkiep, ngukiem, flysword, tuluyen, fly, heal, god.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu duy nhất (plugins/TuTienJail/gui.yml): tiêu đề 'Ngục Phong Linh'. Không có cấu hình rương thưởng (crate), tỷ lệ rơi đồ, quái vật hay shop bán vật phẩm riêng trong thư mục plugin.
- Nút 1 - info (Thông tin án và phong ấn): tên '<glyph:tt_gui_lock> <white>Ngục Phong Linh'. Lore gồm: 'Chuộc tù để khôi phục sức mạnh.', 'Còn lại: {minutes} phút' (kèm glyph tt_gui_time), 'Chuộc tù: {price} Cổ Thạch <white><glyph:cothach_icon>', 'Mức phí: {hourly_rate} Cổ Thạch <white><glyph:cothach_icon> / giờ', và khối chỉ số bị phong ấn: 'Máu 100 - Phòng thủ 0', 'Tấn công tối đa 5'.
- Nút 2 - confirm (Thanh toán chuộc tù): tên '<glyph:tt_gui_confirm> <white>Xác nhận chuộc tù'. Lore gồm: 'Trả <gold>{price} Cổ Thạch <white><glyph:cothach_icon> <gray>để được thả.' và '<glyph:tt_gui_click> <yellow>Nhấn để xác nhận thanh toán'.
- Nút 3 - close (Đóng menu): tên '<glyph:tt_gui_back> <white>Ở lại'. Lore gồm: 'Đóng và tiếp tục chấp hành án.'.
- Thế giới và khu vực liên quan: world 'spawn', vị trí NPC tại (-36.5, 32.0, -248.5, bán kính 5.0), vị trí jail Essentials 'ngucmoncuong' tại (-34.18, 32.0, -248.65), vị trí warp và WorldGuard region 'ngucmoncuong' tại quanh (-19.52, 32.0, -185.25).

## 6. Liên Kết Hệ Sinh Thái Plugin
- Essentials: dùng tên jail 'ngucmoncuong' trong plugins/Essentials/jail.yml (world spawn, x: -34.18, y: 32.0, z: -248.65) và warp 'ngucmoncuong' trong plugins/Essentials/warps/ngucmoncuong.yml (world spawn, x: -19.52, y: 32.0, z: -185.25).
- FancyNpcs: NPC Villager 'NgucMonCuong_QuanNguc' (tên hiển thị Quản Ngục) trong plugins/FancyNpcs/npcs.yml đặt tại đúng tọa độ spawn (-36.5, 32.0, -248.5), turnToPlayerDistance: 5, khi bấm ANY_CLICK sẽ chạy lệnh người chơi 'ngucmoncuong'.
- Nexo: giao diện gui.yml sử dụng 6 glyph custom đã định nghĩa trong plugins/Nexo/glyphs/ gồm tt_gui_lock, tt_gui_time, tt_gui_confirm, tt_gui_click, tt_gui_back (file tutien_gui.yml) và cothach_icon (file nexo_defaults/icon.yml).
- PlayerPoints (kinh tế Cổ Thạch): giao diện thanh toán bằng Cổ Thạch, khớp với đơn vị tiền tệ %playerpoints_points% đang dùng trên toàn server (shopxu, shopkey, rank_menu).
- WorldGuard: có region 'ngucmoncuong' trong plugins/WorldGuard/worlds/spawn/regions.yml tại tọa độ min (-22, 31, -188) đến max (-17, 35, -182) nằm lọt trong region 'spawn'.
- MMOItems, MMOCore và hệ sinh thái TuTien (TuTienClass, TuTienPhiKiem): bị chặn các lệnh thao tác khi đang chấp hành án để ngăn lạm dụng kỹ năng, đột phá hoặc bay ngự kiếm.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Không đọc được descriptor từ TuTienJail.jar (size 49053 bytes, lỗi 'unpack requires a buffer of 32 bytes'): không thể kiểm chứng plugin.yml/paper-plugin.yml, phiên bản, danh sách lệnh, quyền hạn, hay class chính trong bước quét tĩnh. Cần kiểm tra trực tiếp tệp JAR xem có bị cắt cụt, hỏng header zip hay dùng công cụ obfuscate/bảo vệ zip.
- Sai lệch tọa độ giữa Jail thực tế và Warp/WorldGuard region ngucmoncuong: trong Essentials/jail.yml và TuTienJail/config.yml, nhà tù và NPC Quản Ngục nằm ở spawn quanh (-36.5, 32.0, -248.5). Tuy nhiên, Essentials/warps/ngucmoncuong.yml và WorldGuard region 'ngucmoncuong' lại đặt tại (-19.52, 32.0, -185.25), cách hơn 60 block theo trục Z. Nếu region 'ngucmoncuong' dùng để chặn tương tác riêng cho khu nhà giam, tù nhân bị nhốt ở (-34.18, 32.0, -248.65) thực tế đang đứng ngoài region 'ngucmoncuong' và chỉ chịu flag của region 'spawn' (nơi đang bật mmo-abilities: allow, mi-weapons: allow, mi-commands: allow).
- Rủi ro lách lệnh chặn trong blocked-commands: danh sách chỉ liệt kê 17 lệnh gốc (như fly, heal, god, skill, dotpha, tutien...). Nếu plugin chỉ so khớp chuỗi lệnh đơn mà không chặn kèm namespace (ví dụ essentials:fly, essentials:heal) hoặc các alias tắt (efly, eheal, egod) và lệnh dịch chuyển (spawn, home, warp, is), tù nhân có thể lách qua khi không bị Essentials Jail khóa toàn bộ lệnh.
- Thiếu file lưu dữ liệu và log không đọc được: dir_report ghi nhận 3 tệp gồm config.yml, gui.yml và 1 tệp .log bị bỏ qua (non_text_.log). Cần kiểm tra tệp .log trực tiếp trên server để chắc chắn plugin không phát sinh lỗi runtime trên Purpur 1.21.11.
- Phụ thuộc vào Resource Pack Nexo và cơ chế tính giá nội bộ: 6 glyph tt_gui_* và cothach_icon đòi hỏi Nexo hoạt động ổn định, nếu người chơi từ chối resource pack sẽ mất biểu tượng GUI. Ngoài ra config.yml không có tùy chọn provider tiền tệ hay công thức làm tròn phút sang Cổ Thạch (chỉ có coins-per-hour: 10), nên thay đổi quy tắc tính tiền chuộc buộc phải sửa code.
