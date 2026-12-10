# Kênh Báo Cáo Plugin: TurtleSoloMedicine (server2_01e721c5)

- **Mã kênh (Unit ID)**: `turtlesolomedicine`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `TurtleSoloMedicine.jar`
- **Nhóm chức năng**: TuTien & Alchemy Support (Hỗ trợ đột phá và dược liệu Bí Cảnh)
- **Trạng thái**: Đang hoạt động (Active) - Có dữ liệu config.yml và gui.yml, nhưng metadata trong JAR bị lỗi đọc (unpack requires a buffer of 32 bytes).

## 1. Vai Trò & Tóm Tắt
TurtleSoloMedicine là plugin tùy chỉnh phục vụ hệ thống hỗ trợ đột phá và phân phối dược liệu Bí Cảnh (1 đến 6) trên server TuTien Skyblock (Purpur 1.21.11). Dữ liệu snapshot chỉ có 2 file cấu hình (config.yml và gui.yml, tổng 3,494 bytes) cùng TurtleSoloMedicine.jar (42,071 bytes). Plugin quản lý thông số hiệu ứng của 3 viên đan hỗ trợ đột phá (Hồi Xuân Đan, Bảo Mệnh Đan, Cửu Chuyển Hoàn Hồn Đan), tỷ lệ rơi dược liệu thường/quý từ Bí Cảnh 1-6 kèm giới hạn ngày toàn server và cá nhân theo giờ Việt Nam, đồng thời cung cấp giao diện tra cứu và nhận nguyên liệu chờ (/danho).

## 2. Dùng Cho Việc Gì Trong Gameplay
TurtleSoloMedicine đóng vai trò là plugin bổ trợ sinh tồn khi đột phá (breakthrough) và điều tiết nguồn cung dược liệu Bí Cảnh trong chuỗi gameplay Tu Tiên - Luyện Đan:
1. Hỗ trợ người chơi trong quá trình đột phá cảnh giới (vốn có sát thương cao và nguy cơ tử vong): cung cấp 3 loại đan hỗ trợ theo cấp độ từ cơ bản đến cao cấp (hồi máu liên tục bằng Hồi Xuân Đan, cứu nguy tức thì bằng Bảo Mệnh Đan, và chặn 1 đòn chí mạng bằng Cửu Chuyển Hoàn Hồn Đan).
2. Kiểm soát kinh tế dược liệu quý tại Bí Cảnh 1 đến 6: thay vì để farm tràn lan, plugin áp dụng cơ chế xét thưởng Boss theo sát thương cao nhất kèm trần ngày cá nhân (3 lần/ngày) và toàn server (36 lần/ngày), tránh lạm phát nguyên liệu luyện đan cấp cao.
3. Cung cấp kênh tra cứu công thức, theo dõi hạn mức ngày và nhận nguyên liệu chờ trực tiếp cho người chơi thông qua menu /danho.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Bộ lọc tỷ lệ rơi dược liệu chung (config.yml -> common.chance-percent): 15.0% khi đánh quái thường tại các nguồn được cấu hình (rơi Linh Dược, Cam Thảo, Sâm, Hỏa Linh Thảo).
- Bộ lọc tỷ lệ rơi dược liệu quý từ Boss (config.yml -> rare.boss-chance-percent): 10.0% xét thưởng 1 nguyên liệu quý cho 1 người chơi đủ điều kiện, ưu tiên người gây sát thương cao nhất.
- Giới hạn nhặt nguyên liệu quý theo ngày (config.yml -> rare): tối đa 3 lần/ngày cho mỗi người chơi (player-daily-limit: 3), tối đa 36 lần/ngày toàn server (server-daily-limit: 36), lưu qua restart và đặt lại vào 00:00 theo múi giờ Asia/Bangkok (giờ Việt Nam).
- Nguồn áp dụng (config.yml -> sources): ['1', '2', '3', '4', '5', 'bicanh6'], tương ứng với Bí Cảnh 1 đến Bí Cảnh 6 trong RozenDungeon.
- Cơ chế hồi phục khi đột phá (config.yml -> healing): thời gian hiệu lực 300 giây (duration-seconds: 300, tức 5 phút), nhịp hồi mỗi 40 ticks (interval-ticks: 40, tức 2 giây), hồi 2.0% máu tối đa mỗi nhịp (max-health-percent: 2.0), không cộng dồn và mất hiệu lực khi chết hoặc đăng xuất.
- Hồi chiêu đan khẩn cấp (config.yml -> healing.emergency-cooldown-seconds): 60 giây cho Bảo Mệnh Đan.
- Hệ thống hàng đợi nhận nguyên liệu chờ (gui.yml -> items.guide): người chơi có thể nhấn để nhận các nguyên liệu đang chờ xử lý trong giao diện.

## 4. Lệnh & Quyền Chính
- /danho : Lệnh người chơi dùng để mở giao diện xem công thức chế tạo, nguồn rơi dược liệu và nhận nguyên liệu chờ (được tham chiếu trong lore của MMOItems/item/dan_duoc_consumable.yml).
- Lưu ý kỹ thuật : File TurtleSoloMedicine.jar (42,071 bytes) gặp lỗi đọc descriptor (unpack requires a buffer of 32 bytes), nên danh sách lệnh đầy đủ, alias, quyền hạn (permissions) và plugin.yml chưa thể trích xuất từ file JAR.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu gui.yml - Tiêu đề: 'Đan hỗ trợ đột phá' (tiếng Việt gốc trong file: Đan hỗ trợ đột phá), gồm 4 mục hiển thị chính: hoi-xuan, bao-menh, hoan-hon, guide. Các placeholder động gồm {heal_percent}, {heal_interval}, {heal_minutes}, {cooldown_seconds}, {cooldown_remaining}, {rare_chance}, {used_today}, {player_limit}, {server_limit}.
- Vật phẩm 1 (hoi-xuan) - Hồi Xuân Đan (MMOItems: DAN_DUOC_CONSUMABLE.HOI_XUAN_DAN, chất liệu HONEY_BOTTLE, bậc HAPHAM, max-stack 16): Hồi 2.0% máu tối đa mỗi 2 giây (40 ticks) trong 5 phút (300 giây) khi đang đột phá; không cộng dồn; mất hiệu lực khi hết hạn, chết hoặc đăng xuất. Công thức hiển thị: Linh Dược 2 KG, Cam Thảo x4, Lão Sơn Sâm x2, Lò bậc 1, công thức mở sẵn.
- Vật phẩm 2 (bao-menh) - Bảo Mệnh Đan (MMOItems: DAN_DUOC_CONSUMABLE.BAO_MENH_DAN, chất liệu ENCHANTED_GOLDEN_APPLE, bậc THUONGPHAM, max-stack 16): Hồi đầy máu và xóa hiệu ứng xấu, hồi chiêu khẩn cấp 60 giây (đầy máu không tiêu đan). Công thức (gui.yml và TuTienAncient/recipe/wiki_bao_menh_dan.yml - 145 giây, tỷ lệ 100%, lò bậc 3, cần học công thức RECIPE_WIKI_BAO_MENH_DAN): Linh Dược 10 KG (LINH_DUOC x10), Hỏa Linh Thảo x5, Địa Dung Kim Liên x1, Linh Uẩn x8, Long Tinh x1, Tinh Kim x3.
- Vật phẩm 3 (hoan-hon) - Cửu Chuyển Hoàn Hồn Đan (MMOItems: DAN_DUOC_CONSUMABLE.CUU_CHUYEN_HOAN_HON_DAN, chất liệu TOTEM_OF_UNDYING, bậc CUCPHAM, max-stack 1): Chặn 1 đòn chí mạng khi đột phá (hiệu ứng Totem, không cộng thêm lượt hộ mệnh), hiệu lực 15 phút (dan-duoc-duration: 900.0). Công thức (gui.yml và TuTienAncient/recipe/wiki_cuu_chuyen_hoan_hon_dan.yml - 180 giây, tỷ lệ 100%, lò bậc 4, cần học công thức RECIPE_WIKI_CUU_CHUYEN_HOAN_HON_DAN): Linh Dược 12 KG (LINH_DUOC x12), Thiên Niên Nhân Sâm x2, Cửu Diệp Linh Chi Thảo x2, Địa Dung Kim Liên x1, Linh Uẩn x12, Long Tinh x2, Tinh Kim x4.
- Mục 4 (guide) - Nguồn dược liệu Bí Cảnh 1 đến 6: Quái thường rơi Linh Dược, Cam Thảo, Sâm và Hỏa Linh Thảo (tỷ lệ 15.0%); Boss có 10.0% cơ hội xét 1 nguyên liệu quý cho 1 người đủ điều kiện, ưu tiên người gây sát thương cao nhất. Hiển thị tiến độ cá nhân ({used_today}/{player_limit}, mặc định 3) và toàn server ({server_limit}, mặc định 36), cho phép nhấn để nhận nguyên liệu chờ.

## 6. Liên Kết Hệ Sinh Thái Plugin
- RozenDungeon: Cung cấp 6 bản đồ Bí Cảnh ('1', '2', '3', '4', '5', 'bicanh6' tại RozenDungeon/dungeons/) làm nguồn rơi dược liệu cho quái thường và Boss.
- MMOItems: Định nghĩa 3 loại đan thành phẩm trong dan_duoc_consumable.yml (HOI_XUAN_DAN, BAO_MENH_DAN, CUU_CHUYEN_HOAN_HON_DAN), 2 cuốn công thức trong consumable.yml (RECIPE_WIKI_BAO_MENH_DAN, RECIPE_WIKI_CUU_CHUYEN_HOAN_HON_DAN) và toàn bộ nguyên liệu (LINH_DUOC, CAM_THAO, LAO_SON_SAM, HOA_LINH_THAO, DIA_DUNG_KIM_LIEN, LINH_UAN, LONG_TINH, TINH_KIM, THIEN_NIEN_NHAN_SAM, CUU_DIEP_LINH_CHI_THAO).
- TuTienAncient và TurtleDanDao: TuTienAncient/recipe/ lưu công thức luyện đan cho wiki_bao_menh_dan.yml (lò bậc 3, 145 giây) và wiki_cuu_chuyen_hoan_hon_dan.yml (lò bậc 4, 180 giây). TurtleDanDao/config.yml đưa cả 2 công thức này vào danh sách manual-only-recipes và có nhiệm vụ ngày liên quan đến 3 viên Hồi Xuân Đan.
- TuTienCore / TuTienLevel: Hệ thống đột phá của TuTien sử dụng trạng thái đột phá để kích hoạt hiệu ứng hồi máu của Hồi Xuân Đan và chặn đòn chí mạng của Cửu Chuyển Hoàn Hồn Đan.
- ExcellentCrates, TurtleMonthlyTop và TurtleGiftCode: Rương linh_nguyen.yml (ExcellentCrates) có thể rơi giấy công thức Bảo Mệnh Đan và Cửu Chuyển Hoàn Hồn Đan; TurtleGiftCode và TurtleMonthlyTop cũng có phần thưởng liên quan đến 2 loại đan/công thức cao cấp này.
- Resource Pack (ttgui): Giao diện gui.yml sử dụng các thẻ MiniMessage <glyph:tt_gui_heal>, <glyph:tt_gui_health>, <glyph:tt_gui_defense>, <glyph:tt_gui_quest>, <glyph:tt_gui_craft>, <glyph:tt_gui_time>, <glyph:tt_gui_reward>, <glyph:tt_gui_click> để hiển thị icon tùy chỉnh.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc JAR descriptor: TurtleSoloMedicine.jar báo lỗi 'unpack requires a buffer of 32 bytes', khiến plugin.yml/paper-plugin.yml, danh sách lệnh, quyền hạn và thông tin depend/softdepend không đọc được từ snapshot. Cần kiểm tra trực tiếp file JAR gốc trên server để xác nhận lệnh, quyền và tính tương thích Purpur/Folia.
- Thiếu cấu hình bố cục menu và lưu trữ trong YAML: gui.yml chỉ khai báo tiêu đề, tên và lore cho 4 mục mà không có số slot, kích thước GUI, vật liệu hiển thị hay âm thanh; config.yml cũng không có mục cấu hình SQLite/file lưu trữ cho hàng đợi nguyên liệu chờ và hạn mức ngày. Điều này cho thấy bố cục slot, lệnh /danho và cơ chế lưu dữ liệu đang bị hardcode bên trong mã nguồn Java.
- Rủi ro lệch dữ liệu giữa gui.yml và config thực tế: gui.yml tự ghi chú '# Presentation only', nhưng các con số như '15 phút' của Hoàn Hồn Đan hay số lượng nguyên liệu trong lore đang viết cứng dạng chuỗi, không dùng placeholder động. Nếu chỉnh sửa thời lượng (dan-duoc-duration) trong MMOItems hoặc nguyên liệu trong TuTienAncient/recipe/ mà quên sửa gui.yml, người chơi sẽ thấy thông tin sai lệch.
- Chưa thấy file công thức Hồi Xuân Đan trong TuTienAncient/recipe/: TuTienAncient chỉ có wiki_bao_menh_dan.yml và wiki_cuu_chuyen_hoan_hon_dan.yml, không có file cho Hồi Xuân Đan dù gui.yml ghi 'Lò bậc 1 - Công thức mở sẵn' và TurtleDanDao có nhiệm vụ ngày nộp 3 Hồi Xuân Đan. Cần kiểm tra xem công thức Hồi Xuân Đan được nạp trong code của TurtleDanDao/TurtleSoloMedicine hay bị thiếu khi vận hành.
- Cân bằng hạn mức toàn server (server-daily-limit: 36): khi server đông người chơi đi săn Boss Bí Cảnh 1-6, trần 36 nguyên liệu quý mỗi ngày có thể bị đạt sớm trong ngày (reset 00:00 Asia/Bangkok), hoặc bị người chơi dùng nhiều tài khoản phụ để gom hạn mức nếu không có điều kiện lọc cấp độ/cảnh giới chặt chẽ.
- Phụ thuộc Resource Pack và ký tự Unicode trong config gốc: gui.yml gốc sử dụng các glyph <glyph:tt_gui_*> và ký tự Unicode (en-dash, dấu chấm giữa, dấu nhân). Nếu resource pack không đồng bộ hoặc người chơi dùng client không hỗ trợ font ttgui, menu sẽ bị lỗi ký tự ô vuông.
