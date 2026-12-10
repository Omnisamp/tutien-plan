# Kênh Báo Cáo Plugin: TreoMay (server2_01e721c5)

- **Mã kênh (Unit ID)**: `treomay`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `TreoMay.jar`
- **Nhóm chức năng**: TreoMay / Auto-Farm AFK & Auto-Quest Helper
- **Trạng thái**: Đã hoàn tất audit cấu hình thực tế tại plugins/TreoMay và các điểm tích hợp liên plugin trên server2_01e721c5.

## 1. Vai Trò & Tóm Tắt
Plugin tùy chỉnh TreoMay (TreoMay.jar dung lượng 14.66 MB) đóng vai trò hệ thống tự động treo máy đánh quái theo vùng WorldGuard (31 bãi thuộc 5 tầng Bí cảnh) và tự động lặp nhiệm vụ TurtleTutorial (/atq) trên cụm server TuTien Skyblock Purpur 1.21.11.

## 2. Dùng Cho Việc Gì Trong Gameplay
TreoMay là plugin hỗ trợ treo máy tự động đánh quái (AFK farm) và tự động nhận lại nhiệm vụ săn quái tại các bãi Bí cảnh từ tầng 1 đến tầng 5. Trong gameplay Tu Tiên Skyblock, người chơi vào từng bãi quái đã khoanh vùng sẵn trong thế giới Dungeon, dùng lệnh /treomay để nhân vật tự tiếp cận và tấn công quái MythicMobs trong giới hạn thời gian mỗi ngày (mặc định 3600 giây, có thể tăng thêm qua RozenDungeon hoặc gói thành viên), đồng thời dùng /atq để tự động nhận lại nhiệm vụ lặp lại của TurtleTutorial nhằm cày Linh thạch, EXP cảnh giới và vật phẩm rơi một cách rảnh tay nhưng vẫn kiểm soát mật độ người chơi tại từng bãi.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Giới hạn thời gian treo máy mặc định TimeTreoMay là 3600 giây (60 phút) mỗi ngày, IgnoreTime đặt là false, đếm ngược bằng TitleTime trên màn hình và tự động reset theo múi giờ Asia/Ho_Chi_Minh.
- Lưu trữ dữ liệu người chơi bằng SQLite (tệp data.db, tự động lưu mỗi 15 giây theo AutoSaveSeconds), thay thế tệp data_player.yml hiện đang để trống.
- Cấu hình 31 vùng treo máy đang hoạt động (cộng 1 vùng bc1_nhenKhongLo2 bị chú thích tắt) chia theo 5 tầng Bí cảnh với giới hạn số người mỗi bãi (RegionsLimit): Bí cảnh 1 (bc1_baiRanDoc1, bc1_baiRanDoc2, bc1_baiSoiHoang1, bc1_baiSoiHoang2, bc1_baiGauRung1 giới hạn 6 người; bc1_nhenKhongLo1 giới hạn 12 người), Bí cảnh 2 (bc2_baiQuyLua1/2, bc2_baiBachCot1/2, bc2_baiCuongThi1/2, bc2_baiAmHon1/2 giới hạn 6 người), Bí cảnh 3 (bc3_baiHoaYeu1/2, bc3_baiNhamThachQuai1/2, bc3_baiHoaTinhLinh1/2, bc3_baiViemXa1/2 giới hạn 5 người), Bí cảnh 4 (bc4_baiTuyetNhan1, bc4_baiBangLang1, bc4_baiBangTinhLinh1, bc4_baiHanQuy1 giới hạn 6 người), Bí cảnh 5 (bc5_baiHuyetBuc1, bc5_baiHuyetPhapSu1, bc5_baiHuyetTocLinh1, bc5_baiHuyetDoi1 giới hạn 6 người).
- Thông số chiến đấu và di chuyển tự động khi treo máy: RangeAttack 3, RangeSpawn 2, DelayAttack 40, DelayRespawn 20, DelayTeleFront 20, MobPassenger bật (true), MobsWhiteList gồm ZOMBIE và SKELETON, Worlds khai báo là world.
- Tự động chuyển đổi vật phẩm tiêu thụ khi treo máy (DelayChangeItemConsume đều đặt 20): NGOCTHIENSU, CARROT2, CARROT1, GOLDEN_APPLE_ENCHANT, GOLDEN_APPLE.
- Tính năng AutoQuest (/atq): RequireTreoMaySession đặt false (không bắt buộc đang bật /treomay mới được auto nhận lại nhiệm vụ), ReplayDelayTicks đặt 60 (chờ 3 giây sau khi trả nhiệm vụ mới tự nhận lại).

## 4. Lệnh & Quyền Chính
- /treomay : Bắt đầu hoặc bật phiên treo máy tự động đánh quái khi đứng trong vùng quy định.
- /treomay help : Hiển thị danh sách các lệnh của plugin.
- /treomay time : Kiểm tra thời gian treo máy còn lại trong ngày (tính bằng giây).
- /treomay reload : Tải lại cấu hình plugin từ config.yml.
- /treomay reset [player] : Đặt lại dữ liệu treo máy của một người chơi về trạng thái ban đầu.
- /treomay resetall : Đặt lại dữ liệu treo máy của toàn bộ người chơi.
- /treomay addTimeMax <time> [player] : Cộng thêm thời gian treo máy tối đa cho người chơi (được gọi qua console từ RozenDungeon với mức 300 giây).
- /treomay debug : Bật hoặc tắt chế độ ghi log kiểm tra lỗi.
- /atq : Bật chế độ tự động nhận lại nhiệm vụ lặp lại của TurtleTutorial sau khi hoàn thành.
- /atq huy : Hủy chế độ tự động nhận lại nhiệm vụ.
- Lưu ý về quyền hạn: Tệp mô tả bên trong TreoMay.jar không đọc được do lỗi giải nén descriptor (unpack requires a buffer of 32 bytes), nên danh sách node permission cụ thể chưa được xác minh trực tiếp; config.yml có thông báo từ chối quyền NotPerm cho các lệnh quản trị.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Plugin không cấu hình menu GUI, rương (crate) hay cửa hàng (shop) riêng trong thư mục plugins/TreoMay.
- Danh sách 5 khóa vật phẩm tiêu thụ trong DelayChangeItemConsume: NGOCTHIENSU (delay 20), CARROT2 (delay 20), CARROT1 (delay 20), GOLDEN_APPLE_ENCHANT (delay 20), GOLDEN_APPLE (delay 20).
- Danh sách 20 loại quái Bí cảnh cấu hình trong Regions: Tầng 1 (RanDoc, NhenKhongLo, SoiHoang, GauRung), Tầng 2 (QuyLua, BachCot, CuongThi, AmHon), Tầng 3 (HoaYeu, NhamThachQuai, HoaTinhLinh, ViemXa), Tầng 4 (TuyetNhan, BangLang, BangTinhLinh, HanQuy), Tầng 5 (HuyetBuc, HuyetPhapSu, HuyetTocLinh, HuyetDoi).
- Danh sách whitelist mob vanilla trong MobsWhiteList: ZOMBIE, SKELETON.

## 6. Liên Kết Hệ Sinh Thái Plugin
- WorldGuard: Toàn bộ 31 vùng bc1_* đến bc5_* được định nghĩa dạng cuboid trong plugins/WorldGuard/worlds/Dungeon/regions.yml (tên vùng viết thường như bc1_bairandoc1, bc5_baihuyetdoi1).
- MythicMobs: 20 loại quái gán cho các vùng trong config.yml khớp với các tệp mob_dungeon_tang1.yml đến mob_dungeon_tang5.yml (RanDoc, NhenKhongLo, SoiHoang, GauRung, QuyLua, BachCot, CuongThi, AmHon, HoaYeu, NhamThachQuai, HoaTinhLinh, ViemXa, TuyetNhan, BangLang, BangTinhLinh, HanQuy, HuyetBuc, HuyetPhapSu, HuyetTocLinh, HuyetDoi).
- TurtleTutorial: Tính năng AutoQuest (/atq) kết nối trực tiếp với TurtleTutorial để tự động theo dõi và nhận lại các nhiệm vụ săn quái lặp lại tại Bí cảnh (như Dungeon1_Quest_RanDoc, Dungeon1_Quest_SoiHoang, Dungeon1_Quest_NhenKhongLo, Dungeon1_Quest_GauRung, Dungeon5_Quest_HuyetDoi), giúp farm Linh thạch và EXP Tu Tiên tự động.
- RozenDungeon: Các tệp dungeon 1.yml, 2.yml, 3.yml, 4.yml, 5.yml và bicanh6.yml thưởng cho người tiêu diệt bằng lệnh console treomay addTimeMax 300 {killer} (tăng thêm 300 giây treo máy tối đa).
- FancyHolograms: Các hologram đặt tại từng bãi trong thế giới Dungeon (bc1_* đến bc5_*) hiển thị tên bãi quái, giới hạn người chơi và hướng dẫn trực tiếp 3 lệnh /treomay, /atq, /atq huy.
- LeDatSignLink và TurtleGiftCode: Giao diện gói thành viên trong LeDatSignLink/membership-gui quảng bá quyền lợi cộng thêm thời gian /treomay (+1h, +3h, +6h, +12h), và TurtleGiftCode từng phát hành mã UPDATETREOMAY (153 lượt sử dụng).

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lệch cấu hình thế giới trong config.yml: mục Worlds chỉ khai báo world, trong khi toàn bộ 31 vùng WorldGuard bc1_* đến bc5_* và hologram treo máy lại nằm ở thế giới Dungeon. Nếu plugin kiểm tra chặt điều kiện Worlds trước khi xét vùng, người chơi tại Dungeon sẽ bị chặn lệnh; cần kiểm tra lại logic hoặc bổ sung Dungeon vào Worlds.
- Không đọc được plugin.yml/paper-plugin.yml từ TreoMay.jar (lỗi unpack requires a buffer of 32 bytes) và dung lượng JAR lên tới 14,660,207 bytes (khoảng 14.66 MB), nhiều khả năng do đóng gói kèm thư viện SQLite JDBC/dependencies bên trong. Không xác định được phiên bản, danh sách permission chuẩn hoặc mức độ tương thích Folia/Paper từ metadata JAR.
- Lỗi cú pháp gộp dòng trong tích hợp RozenDungeon: tại plugins/RozenDungeon/dungeons/1.yml dòng 301, nhánh thưởng pet bị dính thành chuỗi "- excellentcrates give {killer} linh_thu_so_cap 1- treomay addTimeMax 300 {killer}", làm hỏng cả lệnh trao crate lẫn lệnh cộng 300 giây treo máy ở nhánh này.
- Vật phẩm trong DelayChangeItemConsume có dấu hiệu cấu hình thừa hoặc lệch ID: NGOCTHIENSU, CARROT1, CARROT2 không tìm thấy trong thư mục cấu hình của MMOItems và ItemEdit trên server hiện tại.
- Tồn đọng 85 tệp log ngày rỗng (0 bytes, định dạng dd_mm_yyyy.txt từ 17_08_2026 đến 08_12_2026) trong thư mục plugins/TreoMay/data dù Storage đang dùng SQLITE (data.db kèm file wal/shm).
- Không có cơ chế cấu hình chống lạm dụng nâng cao trong config.yml (như giới hạn số tài khoản theo IP trong cùng vùng hoặc tách quyền thời gian theo rank trong chính plugin), ngoài giới hạn đầu người mỗi bãi qua RegionsLimit và bộ đếm thời gian dùng chung TimeTreoMay.
