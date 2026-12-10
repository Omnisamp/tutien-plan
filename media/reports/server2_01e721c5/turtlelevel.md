# Kênh Báo Cáo Plugin: TurtleLevel (server2_01e721c5)

- **Mã kênh (Unit ID)**: `turtlelevel`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `TurtleLevel (1).jar`
- **Nhóm chức năng**: Hệ thống cấp độ nhân vật và phần thưởng theo mốc (Leveling & Premium Track)
- **Trạng thái**: Đang cài đặt nhưng ở trạng thái cấu hình mẫu / chưa hoàn thiện (mới có 2 cấp thử nghiệm, có dấu hiệu bị bỏ dở hoặc thay thế bởi TuTienLevel).

## 1. Vai Trò & Tóm Tắt
TurtleLevel là plugin quản lý cấp độ nhân vật ("Cấp Độ Rùa") có nhánh thưởng miễn phí và Premium (giá 1000 Points), cộng 3 chỉ số (Máu, Sát thương, Giáp) và chạy lệnh thưởng. Trên server2_01e721c5, plugin mới chỉ có cấu hình mẫu 2 cấp độ chưa hoàn thiện và không có liên kết từ các menu hay plugin khác.

## 2. Dùng Cho Việc Gì Trong Gameplay
TurtleLevel (tên hiển thị trong giao diện là Cấp Độ Rùa) được thiết kế làm hệ thống thăng cấp nhân vật kèm theo bảng phần thưởng theo từng mốc cấp, tương tự mô hình Battle Pass kết hợp cộng chỉ số vĩnh viễn. Trong gameplay, người chơi lên cấp để mở khóa chỉ số cộng thêm gồm Máu (health), Sát thương (damage), Giáp (defense) và nhận vật phẩm hoặc lệnh thưởng tại nhánh miễn phí (rewards). Nếu chi 1000 Points để mua gói Premium qua menu xác nhận, người chơi được mở khóa thêm nhánh thưởng thứ hai (premium-rewards) ở mỗi cấp độ. Tuy nhiên, căn cứ vào dữ liệu thực tế trên server2_01e721c5, plugin này mới dừng ở cấu hình mẫu 2 cấp (cấp 1 và cấp 2) với lệnh thử nghiệm tặng 1 Kim Cương và thông báo say, chưa được nối vào bất kỳ menu hay bảng điểm nào của server, trong khi vai trò Tu Luyện / Level thực tế nhiều khả năng đang do TuTienLevel đảm nhiệm.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Bật cờ phần thưởng tổng rewards-enabled: true trong plugins/TurtleLevel/config.yml (khi tắt sẽ trả về thông báo rewards-disabled: Tính năng phần thưởng hiện đang tạm khóa (Beta)).
- Cơ chế lưu trữ dữ liệu người chơi: storage.type đang đặt là YAML (lưu trong thư mục con plugins/TurtleLevel/userdata, trên snapshot ghi nhận có 1 mục bị bỏ qua khi tải). Config có hỗ trợ tùy chọn SQLITE hoặc MARIADB (MYSQL) nhưng thông số kết nối vẫn để mặc định và chưa kích hoạt.
- Hệ thống 3 chỉ số nhân vật trong stat-names: health (Máu), damage (Sát thương), defense (Giáp), hiển thị theo định dạng stats-format là &7- %stat_name%: &f%stat_value%.
- Cơ chế gói nâng cấp Premium: giá mở khóa cố định premium.cost: 1000 (hiển thị trong GUI và thông báo là 1000 Points), mở khóa nhánh phần thưởng premium-rewards song song với nhánh rewards miễn phí.
- Hệ thống cấp độ hiện tại trong config.yml mới cấu hình đúng 2 mốc thử nghiệm (levels 1 và 2), chưa có cấu hình ngưỡng EXP hoặc nguồn nhận EXP lên cấp trong config.yml.
- Hệ thống thông báo tiếng Việt đầy đủ trong plugins/TurtleLevel/messages.yml gồm 12 khóa: no-permission, player-not-found, reload-success, level-added, level-set, premium-usage, premium-claimed, level-up-success, premium-already-owned, premium-purchased, insufficient-funds, rewards-disabled.

## 4. Lệnh & Quyền Chính
- Không thể trích xuất danh sách lệnh và permission node chính thức từ file TurtleLevel (1).jar (dung lượng 5,306,844 bytes) do công cụ quét JAR gặp lỗi: unpack requires a buffer of 32 bytes, khiến descriptor_type, commands và permissions_count đều trả về rỗng.
- Suy luận từ file messages.yml (không phải từ plugin.yml): plugin có các luồng lệnh và thao tác gồm: tải lại cấu hình (reload-success), cộng cấp độ cho người chơi (level-added: Đã thêm %amount% cấp cho %player%), đặt cấp độ cụ thể (level-set: Đã đặt cấp độ của %player% thành %level%), nhận thưởng Premium theo cấp (premium-claimed, premium-usage), mua gói Premium (premium-purchased, premium-already-owned, insufficient-funds), và kiểm tra quyền hạn (no-permission).
- Tài liệu plugins/TuTienCore/gameplay.md (dòng 1358) có liệt kê TurtleLevel đi kèm LuckPerms để phân quyền, nhưng quét toàn bộ thư mục plugins trên snapshot không thấy bản ghi phân quyền turtlelevel nào được sử dụng trong các menu hay plugin khác.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu chính trong plugins/TurtleLevel/gui.yml: tiêu đề "Cấp Độ Rùa", kích thước 6 hàng (54 ô), ô thông tin cá nhân đặt tại slot 4 (player-info-slot: 4).
- Các nút điều hướng và khung viền trong menu chính: border-item dùng BLACK_STAINED_GLASS_PANE (tên rỗng " "); close-item dùng BARRIER (<glyph:tt_gui_cancel> Đóng); previous-page-item dùng ARROW (<glyph:tt_gui_previous> Trang trước); next-page-item dùng ARROW (<glyph:tt_gui_next> Trang sau).
- Ô thông tin người chơi (player-info): vật phẩm PLAYER_HEAD, tên "<glyph:tt_gui_info> Thông tin cá nhân", lore hiển thị cấp độ (%turtlelevel_level%), trạng thái Premium (%turtlelevel_is_premium%), danh sách chỉ số hiện tại (%turtlelevel_stats%) và dòng gợi ý "<glyph:tt_gui_click> Nhấn để mua Premium!".
- 3 trạng thái hiển thị ô cấp độ trong menu chính: locked-item dùng RED_STAINED_GLASS_PANE (<glyph:tt_gui_lock> Cấp %level%, chưa đạt cấp); current-item dùng YELLOW_STAINED_GLASS_PANE (<glyph:tt_gui_level> Cấp %level%, cấp hiện tại); claimed-item dùng LIME_STAINED_GLASS_PANE (<glyph:tt_gui_level> Cấp %level%, đã nhận thưởng). Cả 3 đều hiển thị %rewards%, %premium_rewards%, %rewards_status%, %premium_rewards_status%.
- Menu xác nhận mua Premium (confirm-gui): tiêu đề "Xác nhận Premium?", kích thước 3 hàng (27 ô), gồm 2 nút: confirm dùng LIME_WOOL (<glyph:tt_gui_confirm> Xác nhận mua, lore "Giá: %cost% Points" và "<glyph:tt_gui_click> Nhấn để mua."), cancel dùng RED_WOOL (<glyph:tt_gui_cancel> Hủy bỏ, lore "<glyph:tt_gui_click> Nhấn để quay lại.").
- Phần thưởng cấu hình chi tiết theo cấp trong config.yml: Cấp 1 nhánh rewards cộng health 2.0, chạy lệnh "say %player% reached level 1!", lore "Nhận thêm máu."; nhánh premium-rewards có stats rỗng [], chạy lệnh "give %player% diamond 1" (tặng 1 Kim Cương), lore "Nhận thêm sát thương.". Cấp 2 nhánh rewards cộng health 2.0, commands rỗng []; nhánh premium-rewards cộng defense 1.0, commands rỗng []. Không có crate, mob, dungeon, shop hay world riêng trong plugin này.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Nexo: gui.yml sử dụng hệ thống icon glyph qua thẻ <glyph:tt_gui_*> gồm tt_gui_confirm, tt_gui_cancel, tt_gui_click, tt_gui_previous, tt_gui_next, tt_gui_info, tt_gui_level, tt_gui_lock, tt_gui_reward. Các glyph này được khai báo thực tế tại plugins/Nexo/glyphs/tutien_gui.yml (font tt_gui:icons).
- PlaceholderAPI: gui.yml dùng các placeholder %turtlelevel_level%, %turtlelevel_is_premium%, %turtlelevel_stats%. Tuy nhiên qua quét toàn bộ plugins/ (loại trừ Essentials/items.json chứa chuỗi turtlelevel2 của thuốc vanilla Turtle Master), không có plugin nào khác (như DeluxeMenus, TAB, SuperiorSkyblock2) gọi các placeholder này.
- PlayerPoints (suy luận từ cấu hình, chưa kiểm chứng được trong mã JAR): gui.yml (Giá: %cost% Points) và messages.yml (Cần %cost% Points) dùng đơn vị Points để mua Premium, khớp với việc server đang cài plugin PlayerPoints.
- TuTienCore và TuTienLevel: plugins/TuTienCore/gameplay.md (dòng 1358) ghi TurtleLevel phụ trách Tu Luyện / Level cùng PlaceholderAPI và LuckPerms, nhưng thực tế trên server đã tồn tại plugin TuTienLevel riêng với bộ cấu hình đầy đủ (levels.yml 22,707 bytes, attributes.yml, rewards.yml, thư mục gui).

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Cấu hình chưa hoàn thiện để vận hành thực tế: config.yml chỉ có 2 cấp (1 và 2), vẫn giữ nguyên lệnh test tiếng Anh ("say %player% reached level 1!") và lệnh tặng vật phẩm vanilla ("give %player% diamond 1") không phù hợp với kinh tế và vật phẩm của server Tu Tiên Skyblock.
- Sai lệch giữa mô tả lore và phần thưởng thực tế ở Cấp 1 (premium-rewards): lore hiển thị "Nhận thêm sát thương." nhưng mục stats lại để rỗng [] và thay bằng lệnh tặng 1 diamond. Nếu bật cho người chơi mua Premium giá 1000 Points sẽ gây hiểu nhầm nghiêm trọng.
- Thiếu trường lore ở Cấp 2: cả rewards và premium-rewards của cấp 2 đều không khai báo lore, có thể làm hiển thị trống hoặc in nguyên chuỗi placeholder chưa thay thế trong giao diện nếu plugin không tự sinh mô tả từ stats.
- Không có cấu hình nguồn EXP và công thức lên cấp trong config.yml: chưa rõ cơ chế kiếm EXP của TurtleLevel (lấy từ giết quái, đào block, hay admin cộng tay qua lệnh), và không đọc được logic này từ JAR do lỗi unpack descriptor.
- Lỗi đọc descriptor JAR và đặt tên file không chuẩn: file tên "TurtleLevel (1).jar" (có dấu cách và hậu tố trùng lặp) và gặp lỗi "unpack requires a buffer of 32 bytes" khi phân tích plugin.yml/paper-plugin.yml, nên chưa kiểm chứng được api-version (tương thích Purpur 1.21.11), danh sách lệnh, quyền hạn, và cách cộng stat (có xung đột hay cộng dồn với TuTienLevel / MMOItems / MythicLib hay không).
- Rủi ro trùng lặp hệ thống với TuTienLevel: server đang có cả TurtleLevel và TuTienLevel, trong khi toàn bộ DeluxeMenus, TAB, SuperiorSkyblock2 không hề tham chiếu TurtleLevel. Cần rà soát tắt hoặc gỡ bỏ TurtleLevel (1).jar nếu đã chuyển hoàn toàn sang TuTienLevel để tránh tốn RAM và gây nhầm lẫn dữ liệu.
- Lưu trữ YAML: storage.type đang để YAML (tạo file riêng trong userdata); nếu sử dụng chính thức trên server đông người chơi cần chuyển sang SQLITE hoặc MARIADB để tránh nghẽn I/O.
