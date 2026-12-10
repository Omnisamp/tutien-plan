# Kênh Báo Cáo Plugin: TuTienRebirth (server2_01e721c5)

- **Mã kênh (Unit ID)**: `tutienrebirth`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `TuTienRebirth.jar`
- **Nhóm chức năng**: Hệ thống Luân Hồi và Chuyển Sinh - TuTien Progression
- **Trạng thái**: Hoàn tất phân tích cấu hình thực tế và dữ liệu người chơi của TuTienRebirth trên server2_01e721c5

## 1. Vai Trò & Tóm Tắt
Plugin TuTienRebirth chịu trách nhiệm vận hành hệ thống Luân Hồi - Chuyển Sinh cho toàn bộ server server2_01e721c5. Plugin lưu trữ số lần Luân Hồi và mốc checkpoint của 186 người chơi trong data.yml, kiểm tra các điều kiện về tiền tệ, cấp độ và cảnh giới, đồng thời kích hoạt chuỗi reset và cộng thưởng liên thông với TuTienCore, TuTienLevel, MMOCore, TuTienHonPhien và DeluxeMenus.

## 2. Dùng Cho Việc Gì Trong Gameplay
TuTienRebirth là plugin cốt lõi quản lý cơ chế Luân Hồi hay Chuyển Sinh trên server Tu Tiên Skyblock. Trong vòng lặp gameplay, khi người chơi đạt đủ ngưỡng tu luyện cơ bản là Nguyên Anh Viên Mãn, cấp 100 TuTienLevel, cấp 100 MMOCore và đủ Linh Thạch, họ thực hiện Luân Hồi để đổi tiến trình hiện tại lấy giới hạn cảnh giới cao hơn từ Hóa Thần tới Hồng Mông, tăng tốc độ tu luyện, cộng thêm phần trăm Tu Vi nhận được, nhận điểm thuộc tính, điểm thần thông, cũng như mở khóa các nội dung cao cấp như Bí Cảnh Lôi Đình Tháp. Cơ chế catch-up x2.0 giúp người chơi quay lại mốc cũ nhanh hơn sau mỗi lần chuyển sinh.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Giới hạn và điều kiện Luân Hồi: tối đa 1000 lần Luân Hồi - max-rebirth: 1000. Chi phí ban đầu 1000000.0 Linh Thạch, tăng 25.0% sau mỗi lần. Yêu cầu cấp TuTienLevel 100, cấp MMOCore 100, và cảnh giới id 5 - Nguyên Anh Viên Mãn cho lần đầu, mỗi lần sau tăng yêu cầu thêm 1 tầng nhỏ.
- Cơ chế reset tiến trình: khi Luân Hồi sẽ reset EXP và Level của TuTienLevel về 1, reset cấp MMOCore, reset Cảnh giới về 1 - Phàm Nhân, reset Tu vi về 1, và theo mô tả reward-preview còn reset cấp Tôn Hồn Phiên.
- Phần thưởng cố định và tăng tiến: tặng 5 điểm thuộc tính mặc định và 1 điểm thần thông mặc định mỗi lần Luân Hồi. Phần per-rebirth-stats và tutien-buffs đang để trống. Kích hoạt tuvi-bonus-percent cho nguồn tuluyen với mức cộng 50% mỗi lần Luân Hồi - base 0.0, max 0.0.
- Cơ chế bắt kịp mốc cũ - catch-up: đang bật với hệ số 2.0. Hệ thống lưu checkpoint gồm cảnh giới, tiểu cảnh giới và tu vi cao nhất đạt được trong data.yml. Khi cày lại dưới mốc checkpoint, lượng Tu Vi nhận thêm được nhân x2.0, qua mốc thì hết x2.0 nhưng giữ nguyên bonus Luân Hồi. Không bắt buộc cày tới mốc cũ mới được Luân Hồi tiếp.
- Hiệu ứng chuyển cảnh - cinematic: bật Title LUÂN HỒI và Subtitle Căn cơ tái tạo - Lần {rebirth} trong 60 ticks - 3 giây. Phần cinematic ModelEngine - model_staff_spin_one_hand, animation 7sao, camera bone camera, thời lượng 980 ticks - đang tắt.
- Dữ liệu thực tế trong data.yml: tổng dung lượng 23191 bytes, lưu trữ 186 người chơi theo UUID. Số lần Luân Hồi dao động từ 1 đến 26 lần, trung bình 6.91 lần, checkpoint cảnh giới cao nhất ghi nhận là realm 15 - Chuẩn Thánh và mức tu vi cao nhất tới 4.6E9 ở người chơi 18 lần Luân Hồi tại realm 12.

## 4. Lệnh & Quyền Chính
- Lệnh /rebirth: được gọi từ NPC chuyensinh trong FancyNpcs, gắn hologram trong FancyHolograms tại spawn và nằm trong danh sách cho phép của CommandHider. Khi chạy sẽ mở giao diện GUI Luân Hồi 27 ô.
- Lệnh console thực thi khi Luân Hồi thành công: tutienlevel setexp {player} 0, tutienlevel setlevel {player} 1, canhgioi set {player} 1, tuvi set {player} 1, tutienlevel attribute addpoints {player} 5, tutienlevel skillpoints give {player} 1.
- Lệnh thu hồi quyền khi bật consume-required-permission: lp user {player} permission unset {required_permission} - hiện đang tắt vì consume-required-permission là false và required-permission đang để trống.
- Thông báo trong messages.yml có nhắc tới lệnh reload - Đã reload cấu hình và kiểm tra quyền - không có quyền, nhưng danh sách lệnh đầy đủ và permission node trong plugin.yml của TuTienRebirth.jar chưa trích xuất được do lỗi đọc descriptor JAR: unpack requires a buffer of 32 bytes.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu chính - gui trong config.yml: tiêu đề hiện tại là &8Luân Hồi | MineRua.com, kích thước 27 ô - 3 hàng rương. Không có rương quay, shop hay quái riêng trong plugin này.
- Ô nền - filler: BLACK_STAINED_GLASS_PANE với tên rỗng.
- Nút thực hiện Luân Hồi - slot 13: vật phẩm NETHER_STAR, tên <glyph:tt_gui_quest> Luân Hồi. Lore hiển thị điều kiện Linh Thạch - icon <glyph:linhthach_icon>, cấp độ - icon <glyph:tt_gui_level>, cảnh giới hiện tại và yêu cầu, danh sách phần thưởng kế tiếp, số lần Luân Hồi hiện tại trên 1000, mốc tích lũy checkpoint và hệ số bắt kịp x2.0. Dùng dấu màu xanh lá cho điều kiện đạt và đỏ cho điều kiện chưa đạt.
- Nút Hướng dẫn Luân Hồi - slot 15: vật phẩm BOOK, tên <glyph:tt_gui_info> Hướng dẫn Luân Hồi. Lore giải thích điều kiện chuyển sinh, quy tắc lần tiếp theo tăng cao hơn 1 tầng nhỏ - hết Viên Mãn sang Sơ Kỳ cảnh giới sau, và cơ chế x2.0 Tu Vi khi tu luyện dưới mốc đã lưu.
- Nút Đóng - slot 22: vật phẩm BARRIER, tên <glyph:tt_gui_cancel> Đóng.
- Phần thưởng nhắn tin mở rộng trong messages: có thông báo linh-can-reroll-awarded và physique-reroll-awarded tặng +1 lượt roll Linh Căn và +1 lượt roll Thể Chất khi đủ điều kiện trong code plugin.

## 6. Liên Kết Hệ Sinh Thái Plugin
- TuTienCore: quản lý cảnh giới và tu luyện. Trong TuTienCore/realms.yml, các cảnh giới từ Hóa Thần - id 6 trở đi yêu cầu số lần Luân Hồi tối thiểu từ 1 tới 14 ở Hồng Mông - id 19. Trong TuTienCore/config.yml, mục tu-luyen.rebirth-speed-bonus đang bật, giảm 20.0% thời gian mỗi chu kỳ tu luyện cho mỗi lần Luân Hồi, tối đa 80.0%.
- TuTienLevel: kiểm tra điều kiện cấp 100, sau đó bị reset về cấp 1 với EXP 0 và nhận +5 điểm thuộc tính, +1 điểm thần thông qua lệnh console.
- MMOCore: kiểm tra điều kiện cấp 100 - mmocore-required-level: 100 và reset cấp MMOCore - reset-mmocore-level: true.
- TuTienHonPhien: giao diện reward-preview ghi rõ Reset Cấp tôn hồn phiên sau Luân Hồi. TuTienHonPhien/config.yml có cấu hình rebirth-skin-queued và rebirth-skin-returned để cất giữ và hoàn trả skin Tôn Hồn Phiên nếu túi đồ bị đầy khi Luân Hồi.
- DeluxeMenus: menu bicanh_menu.yml sử dụng placeholder %tutienrebirth_rebirth% để kiểm tra điều kiện mở khóa Bí Cảnh số 6 - Lôi Đình Tháp, yêu cầu tối thiểu 2 lần Luân Hồi và 20000000 Linh Thạch.
- FancyNpcs và FancyHolograms: NPC chuyensinh tại thế giới spawn, tọa độ x 4.71, y 47.0, z -378.43 gắn hologram Độ kiếp - NHẤN ĐỂ MỞ /rebirth và chạy lệnh /rebirth khi người chơi tương tác.
- CommandHider: mở whitelist cho lệnh rebirth trong config.yml để người chơi sử dụng bình thường.
- LuckPerms và Vault Economy: trừ Linh Thạch qua hệ thống tiền tệ khi Luân Hồi và có sẵn mẫu lệnh lp user {player} permission unset nếu bật tiêu hao quyền.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc descriptor file JAR: TuTienRebirth.jar có dung lượng 58131 bytes nhưng công cụ trích xuất báo lỗi unpack requires a buffer of 32 bytes, khiến plugin.yml, phiên bản, tác giả, danh sách lệnh admin và các permission node chưa xác minh được trực tiếp từ bytecode hay descriptor.
- Dấu vết thương hiệu cũ: tiêu đề GUI trong config.yml vẫn giữ chuỗi MineRua.com, cần cập nhật lại nếu đổi sang thương hiệu mới.
- Rủi ro cân bằng kinh tế và chỉ số dài hạn: max-rebirth đặt tới 1000 trong khi required-money tăng cấp số nhân 25% mỗi lần. Đến lần thứ 26 chi phí đã đạt khoảng 264.7 triệu Linh Thạch, nếu tiến xa hơn sẽ vượt ngưỡng hợp lý của kinh tế server. Bên cạnh đó tuvi-bonus-percent cộng 50% mỗi lần với max 0.0 không giới hạn trần, ở mức 26 lần Luân Hồi đã cộng tới 1300% tu vi từ tuluyen.
- Phụ thuộc chuỗi lệnh console để reset: việc reset TuTienLevel và TuTienCore thực hiện qua 4 lệnh console rời rạc. Nếu có lỗi plugin đích hoặc người chơi thoát ngay lúc chạy cinematic 60 ticks, dữ liệu giữa các plugin có nguy cơ không đồng bộ.
- Lưu trữ phẳng bằng file data.yml: hiện tại có 186 người chơi - 23191 bytes. Nếu số lượng người chơi tăng lên vài nghìn, thao tác đọc ghi YAML đồng bộ dễ gây tụt TPS so với lưu SQLite hoặc cơ sở dữ liệu.
- Cấu hình rỗng và thuật ngữ chưa đồng nhất: per-rebirth-stats chứa một chuỗi rỗng trong danh sách có thể gây chạy lệnh rỗng nếu code không lọc kỹ. Về mặt thuật ngữ, plugin dùng tên Luân Hồi và lệnh /rebirth, trong khi NPC, hologram và Bi Cảnh lại ghi Độ kiếp hoặc Chuyển sinh, còn menu giải tán đảo của SuperiorSkyblock2 lại dùng tên Luân Hồi Chuyển Thế, dễ khiến người chơi mới nhầm lẫn.
