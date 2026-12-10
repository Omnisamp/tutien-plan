# Kênh Báo Cáo Plugin: TurtleGiftCode (server1_7943d656)

- **Mã kênh (Unit ID)**: `turtlegiftcode`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `TurtleGiftCode-1.0.0.jar`
- **Nhóm chức năng**: Hệ thống Giftcode, Khuyến mãi và Theo dõi Giới thiệu - Economy, Retention, Promotion
- **Trạng thái**: Đang hoạt động một phần, nhưng tồn tại lỗi lệch tích hợp plugin phần thưởng và xung đột addon referral do MySQL đang tắt

## 1. Vai Trò & Tóm Tắt
TurtleGiftCode là plugin quản lý mã quà tặng và theo dõi chiến dịch giới thiệu của hệ sinh thái LeDat, đóng vai trò phát phúc lợi tân thủ, đền bù và thưởng sự kiện cho server Tu Tiên server1_7943d656. Plugin đã từng xử lý hơn 3200 lượt nhập mã trong dữ liệu lưu trữ, nhưng hiện tại phần lớn mã đã hết lượt và nhiều lệnh thưởng đang lệch với bộ plugin thực tế của server.

## 2. Dùng Cho Việc Gì Trong Gameplay
TurtleGiftCode đóng vai trò kênh phát quà tân thủ, quà đền bù bảo trì, quà cập nhật phiên bản và theo dõi nguồn người chơi từ YouTube, TikTok hay cộng đồng. Trong gameplay Tu Tiên MMORPG, người chơi nhận mã để lấy tiền tệ, đan dược tăng tu vi và chiến đấu, vật liệu đột phá cảnh giới, phi kiếm, nhẫn phụ kiện, vé boss sự kiện, buff luyện khí và chìa khóa mở rương. Người chơi tương tác trực tiếp qua lệnh /code, giao diện rương 54 ô, NPC GiftCode tại khu vực spawn hoặc cửa sổ nhập mã giới thiệu tự động khi mới tham gia server.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Lưu trữ và API: server-id đang để là skyblock, debug tắt, REST API đang bật ở cổng 1025 có xác thực Bearer token đã được ẩn, MySQL đang tắt nên dữ liệu lưu hoàn toàn trên YAML gồm codes.yml dung lượng 243870 bytes, items.yml dung lượng 82695 bytes và player-seen.yml với 9 bản ghi thời gian truy cập.
- Chống gian lận và chống clone: hỗ trợ giới hạn theo người chơi, theo địa chỉ IP, tổng lượt toàn server, chặn tài khoản tên giống nhau bằng block-similar-names: true, kiểm tra thời gian chơi tối thiểu hoặc tối đa, hẹn giờ hết hạn và yêu cầu liên kết Discord qua /link.
- Mã CHAOMUNGTUTIEN: đang bật, không giới hạn tổng lượt, giới hạn 1 lượt mỗi người và 1 lượt mỗi IP, đã có 2153 lượt nhận trong codes.yml. Phần thưởng gồm 1 CUU_THIEN_HUYEN_HOA_RARE loại LUA_THAN, 30000 tiền qua eco give và 1 altar1-5 qua luyendan give.
- Mã DENBU: đang bật, giới hạn 200 lượt và đã đạt đủ 200/200 lượt. Phần thưởng gồm 1 CRATE_TU_VI_DAN_DUNG loại DAN_DUOC_CONSUMABLE, 100000 tiền và 1 tier3 qua lk give.
- Mã DENBU2: đang bật, giới hạn 150 lượt và đã đạt đủ 150/150 lượt. Phần thưởng gồm 15 DOT_PHA_DAN loại MATERIAL, 1 THANH_PHONG_KIEM loại FLY_SWORD và 400000 tiền.
- Mã TONG_MON_UPD_TIEPTHEO: đang tắt, giới hạn 300 lượt và đã ghi nhận đủ 300 lượt, hạn 1/7/2026 00:00:00. Phần thưởng gồm 1 TINH_TU_DAN loại DAN_DUOC, 50000 tiền, buff 200 trong 10m qua tutienforge buff và 2 chìa khóa linh_nguyen qua excellentcrates.
- Mã DENBUUPDATE: đang bật, giới hạn 100 lượt và đã đạt đủ 100/100 lượt, hạn 1/7/2029 00:00:00. Phần thưởng gồm 1 THIEN_DE_BAU loại CONSUMABLE, 100000 tiền, buff 200 trong 10m qua tutienforge buff và 1 chìa khóa linh_nguyen qua excellentcrates.
- Mã 129: đang tắt, giới hạn 10 lượt và đã có 7 lượt nhận, hạn 1/7/2029 00:00:00. Phần thưởng gồm 129 điểm qua points give.
- Mã UPDATEv18: đang bật, giới hạn 80 lượt và đã đạt đủ 80/80 lượt, hạn 1/7/2029 00:00:00. Phần thưởng gồm 5 TICKETBOSSEVENT loại CONSUMABLE, 1 rương ruong_van_co_tri_an qua excellentcrates give, 1 THANH_LINH_NHAN loại ACCESSORY, 1 HOM_EVENT_FREE loại CONSUMABLE và 100000 tiền.
- Mã KEYEVENT: đang bật, giới hạn 80 lượt và đã đạt đủ 80/80 lượt, hạn 1/7/2029 00:00:00. Phần thưởng gồm 1 chìa khóa ruong_van_co_tri_an qua excellentcrates key give.
- Dữ liệu code cũ trong codes.yml nhưng không còn trong config.yml: community có 1 lượt, 16/6/2026 có 50 lượt, DENBURANK có 50 lượt từng dùng để set rank vip1UPDATEv1.8 qua LuckPerms nhưng đã bị khóa ghi chú, DENBU1 có 113 lượt.
- Addon referral-tracking.yml: đang bật, tự động hiện bảng GIFTCODE sau 20 ticks khi vào server và nhắc lại sau 48 giờ nếu bỏ qua, kiểm tra xác minh mỗi 60 giây qua PlaceholderAPI. Đang cấu hình 3 mã mẫu dưới nhóm tracking-01 là EARTH_YOUTUBE tặng 3 diamond, EARTH_TIKTOK tặng 5 emerald và EARTH_MEMBER tặng 16 iron_ingot.

## 4. Lệnh & Quyền Chính
- Lệnh người chơi: /code để mở menu hoặc nhập giftcode, đang được bật trong config.yml qua tùy chọn player-code-command-enabled: true và không yêu cầu permission mặc định.
- Lệnh người chơi addon giới thiệu: /referral để mở lại bảng nhập mã referral bất kỳ lúc nào sau khi bỏ qua popup.
- Lệnh quản trị: /giftcode create, /giftcode clone, /giftcode saveitem, /giftcode giveitem, /giftcode history và các nhánh quản lý code như xóa, bật, tắt, gán code cá nhân, đặt quyền, reload, xem info, list, stats được ghi nhận trong messages.yml.
- Lệnh NPC kích hoạt: tại thế giới spawn, tọa độ x -617.5, y 169.0, z -24.5, NPC GiftCode của FancyNpcs chạy lệnh player_command là code khi người chơi bấm vào.
- Quyền và điều kiện từng mã: các mã hiện có trong config.yml đều đặt require-permission: false, discord-link: false, require-playtime: 0, chỉ áp dụng giới hạn lượt và chống clone theo IP và tên tương tự. Dữ liệu file jar không trích xuất được danh sách permission node do lỗi đọc descriptor.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu Gift Codes trong messages.yml: bố cục 6 hàng 9 cột tổng 54 ô. Viền dùng BLACK_STAINED_GLASS_PANE, 28 ô mã code dùng PAPER khi có thể nhận, MAP khi đã nhận, GRAY_DYE khi hết hạn và BARRIER khi đã tắt. Nút chuyển trang dùng ARROW, nút Thông Tin Của Bạn dùng BOOK hiển thị tổng code, số đã dùng và số chưa dùng. Âm thanh phản hồi gồm ENTITY_PLAYER_LEVELUP khi thành công và ENTITY_VILLAGER_NO khi thất bại, kèm title THÀNH CÔNG và thông báo toàn server.
- Menu Referral GIFTCODE trong addons/referral-tracking.yml: hỗ trợ cả giao diện Dialog hiện đại và giao diện legacy gồm nút xác nhận Nhập mã giftcode và nút Bỏ qua.
- Vật phẩm lưu trong items.yml - mocnap1 và 5DotPhaDan: 5 ender_eye tên Đột Phá Đan, ID MMOItems DOT_PHA_DAN loại MATERIAL bậc Trung Phẩm, mô tả rơi ở Bí cảnh T1-10 tỷ lệ 10-30 phần trăm, dùng để đột phá Đại Cảnh Giới.
- Vật phẩm lưu trong items.yml - ChienYDan: 1 blaze_powder tên Chiến Ý Đan, ID CHIEN_Y_DAN loại DAN_DUOC trang bị bậc Cực Phẩm, yêu cầu cấp 24 và Cảnh giới 3 Trúc Cơ, hiệu lực 300 giây, tăng 4.0 sát thương vũ khí, 4.0 sát thương PvE, 6.0 sát thương chí mạng.
- Vật phẩm lưu trong items.yml - TamNhanDan: 1 ender_eye tên Tâm Nhãn Đan, ID TAM_NHAN_DAN loại DAN_DUOC trang bị bậc Thượng Phẩm, yêu cầu cấp 14 và Cảnh giới 2 Luyện Khí, hiệu lực 420 giây, tăng 2.0 sát thương vũ khí, 2.0 tỷ lệ chí mạng, 5.0 sát thương chí mạng.
- Vật phẩm lưu trong items.yml - HuyenNhanDan: 1 slime_ball tên Huyền Thần Đan, ID CRATE_HUYEN_THAN_DAN loại DAN_DUOC trang bị bậc Cực Phẩm, yêu cầu cấp 18 và Cảnh giới 3, hiệu lực 360 giây, tăng 2.2 phòng thủ, 1.5 giảm sát thương, 14.0 máu tối đa, 2.0 sát thương PvE.
- Vật phẩm lưu trong items.yml - TamDucDan: 1 slime_ball tên Tâm Túc Đan, ID TAM_TUC_DAN loại DAN_DUOC trang bị bậc Thượng Phẩm, yêu cầu cấp 16 và Cảnh giới 2 Luyện Khí, hiệu lực 360 giây, tăng 18.0 mana tối đa, 2.0 sát thương kỹ năng, 2.0 giảm hồi chiêu.
- Vật phẩm lưu trong items.yml - NgocCotDan: 1 diamond tên Ngọc Cốt Đan, ID NGOC_COT_DAN loại DAN_DUOC trang bị bậc Thượng Phẩm, yêu cầu cấp 15 và Cảnh giới 2, hiệu lực 480 giây, tăng 1.6 phòng thủ, 1.5 giảm sát thương, 12.0 máu tối đa.
- Vật phẩm lưu trong items.yml - ChienThanDan: 1 blaze_powder tên Chiến Thần Đan, ID CRATE_CHIEN_THAN_DAN_DUNG loại DAN_DUOC_CONSUMABLE sử dụng bậc Cực Phẩm, yêu cầu cấp 16 và Cảnh giới 2 Luyện Khí, hiệu lực 150 giây, tăng 6.0 sát thương vũ khí, 4.0 sát thương PvE, 8.0 sát thương chí mạng.
- Vật phẩm lưu trong items.yml - HoTheDanThuongHang: 1 diamond tên Hộ Thể Đan Thượng Hạng, ID CRATE_HO_THE_DAN_DUNG loại DAN_DUOC_CONSUMABLE sử dụng bậc Thượng Phẩm, yêu cầu cấp 12 và Cảnh giới 2, hiệu lực 210 giây, tăng 2.5 phòng thủ, 2.0 giảm sát thương, 18.0 máu tối đa.
- Vật phẩm lưu trong items.yml - KhiVanDanThuongHang: 1 amethyst_shard tên Khí Vận Đan Thượng Hạng, ID CRATE_KHI_VAN_DAN_DUNG loại DAN_DUOC_CONSUMABLE sử dụng bậc Thượng Phẩm, yêu cầu cấp 10 và Cảnh giới 2, hiệu lực 210 giây, tăng 1.2 tỷ lệ chí mạng, 12.0 may mắn rèn.
- Vật phẩm lưu trong items.yml - TaiLocDanThuongHang: 1 gold_ingot tên Tài Lộc Đan Thượng Hạng, ID CRATE_TAI_LOC_DAN_DUNG loại DAN_DUOC_CONSUMABLE sử dụng bậc Thượng Phẩm, yêu cầu cấp 10 và Cảnh giới 2, hiệu lực 240 giây, tăng 16.0 bonus tiền từ quái Mythic.
- Vật phẩm lưu trong items.yml - TuViDanThuongHang: 1 experience_bottle tên Tu Vi Đan Thượng Hạng, ID CRATE_TU_VI_DAN_DUNG loại DAN_DUOC_CONSUMABLE sử dụng bậc Thượng Phẩm, yêu cầu cấp 10 và Cảnh giới 2, hiệu lực 240 giây, tăng 10.0 mana tối đa, 14.0 bonus Tu Vi.
- Vật phẩm lưu trong items.yml - ChienyDanDung: 1 blaze_powder tên Chiến Ý Đan Dùng, ID CHIEN_Y_DAN_DUNG loại DAN_DUOC_CONSUMABLE sử dụng bậc Thượng Phẩm, yêu cầu cấp 12 và Cảnh giới 2, hiệu lực 150 giây, tăng 5.0 sát thương vũ khí, 3.0 sát thương PvE, 5.0 sát thương chí mạng.
- Vật phẩm lưu trong items.yml - ThanQuang: 1 echo_shard tên Thần Quang, ID THAN_QUANG loại MATERIAL bậc Thần Phẩm, mô tả rơi ở Tiên Phủ cấp 9-10 khi hóa linh tu luyện kết tinh, dùng nâng Tiên Phủ và Rèn.
- Vật phẩm lưu trong items.yml - HoiLinhDan: 1 slime_ball tên Hồi Linh Đan, ID HOI_LINH_DAN loại DAN_DUOC trang bị bậc Hạ Phẩm, yêu cầu cấp 5 và Cảnh giới 1 Phàm Nhân, hiệu lực 540 giây, tăng 8.0 mana tối đa, 0.2 hồi máu, 0.25 hồi mana.
- Rương và chìa khóa trong config.yml: linh_nguyen và ruong_van_co_tri_an được gọi qua lệnh excellentcrates, nhưng hệ thống rương thực tế trên server đang là HexoCrates với các file tt_bicanh_cao_cap.yml, tt_bicanh_so_cap.yml, tt_gacha_artifact_skill.yml, tt_gacha_enchant_weapon.yml, tt_gacha_pet.yml, tt_linh_thach.yml, tt_ngoai_hinh.yml, tt_tan_thu.yml và tt_tien_bao.yml.

## 6. Liên Kết Hệ Sinh Thái Plugin
- MMOItems: lệnh reward-execute gọi mi give để phát vật phẩm thuộc các nhóm LUA_THAN, DAN_DUOC_CONSUMABLE, MATERIAL, FLY_SWORD, DAN_DUOC, CONSUMABLE, ACCESSORY và items.yml lưu trữ 15 ItemStack mang dữ liệu MMOItems.
- Essentials và Vault: lệnh eco give dùng để cộng tiền linh thạch hoặc xu từ 30000 đến 400000 khi nhập code.
- TuTienCore và TuTienForge: lệnh luyendan give phát lò luyện đan altar1-5 và lệnh tutienforge buff tăng chỉ số 200 trong 10 phút.
- PlayerPoints: lệnh points give dùng cho mã 129 để cộng 129 điểm.
- LeDatSignLink và LeDatLobbySign: kiểm tra trạng thái liên kết Discord và tài khoản qua placeholder signlink_linked với chu kỳ 60 giây trong addon referral và tùy chọn discord-link.
- FancyNpcs và FancyHolograms: đặt NPC GiftCode phát sáng xanh lá cầm totem_of_undying tại spawn và gắn hologram Spawn_GiftCode_Display kêu gọi nhập quà tân thủ.
- LeDatFunnel: theo dõi lưu lượng người chơi qua cờ turtle-giftcode: true trong cấu hình phân tích.
- ExcellentCrates và plugin lk: config.yml đang gọi lệnh excellentcrates và lk give nhưng trên thư mục plugins của server hiện không có hai plugin này mà đang dùng HexoCrates.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Xung đột nghiêm trọng giữa addon referral và MySQL: addons/referral-tracking.yml đang bật enabled: true nhưng config.yml lại tắt mysql.enabled: false. Điều này khiến tính năng referral không thể lưu dữ liệu bảo vệ giới hạn và sẽ trả thông báo lỗi cho người chơi. Ngoài ra 3 mã referral vẫn để cấu hình mẫu của cụm Earth như EARTH_YOUTUBE, EARTH_TIKTOK, EARTH_MEMBER tặng kim cương, ngọc lục bảo, sắt không hợp với gameplay Tu Tiên.
- Lệnh phát rương và chìa khóa sai plugin: các mã TONG_MON_UPD_TIEPTHEO, DENBUUPDATE, UPDATEv18, KEYEVENT gọi lệnh excellentcrates trong khi server không cài ExcellentCrates mà dùng HexoCrates. Tương tự mã DENBU gọi lk give không có plugin tương ứng trong thư mục plugins, gây thất thoát phần thưởng khi người chơi nhập code.
- ID vật phẩm MMOItems không khớp thư mục hiện tại: các ID như CUU_THIEN_HUYEN_HOA_RARE, CRATE_TU_VI_DAN_DUNG, DOT_PHA_DAN, THANH_PHONG_KIEM, TINH_TU_DAN, THIEN_DE_BAU, TICKETBOSSEVENT, THANH_LINH_NHAN, HOM_EVENT_FREE trong config.yml không thấy định nghĩa cấp gốc trong các file plugins/MMOItems/item/*.yml, nguy cơ lệnh mi give thất bại. Đồng thời 15 vật phẩm đã lưu trong items.yml hiện chưa được gọi trong bất kỳ mã nào của config.yml.
- Hầu hết mã đang bật đều đã hết lượt: trong 6 mã đang enable: true thì DENBU 200/200, DENBU2 150/150, DENBUUPDATE 100/100, UPDATEv18 80/80 và KEYEVENT 80/80 đều đã đạt trần limit-per-code, chỉ còn duy nhất CHAOMUNGTUTIEN là không giới hạn lượt nhập.
- Lưu trữ YAML phình to và thiếu tối ưu cụm: codes.yml đã đạt 243870 bytes với hơn 3200 UUID, IP và tên người chơi nằm trong một file phẳng, dễ gây giật lag khi đọc ghi đồng bộ. server-id vẫn để mặc định là skyblock thay vì định danh cụm Tu Tiên.
- Lỗi cú pháp config và bảo mật API: dòng broadcast-redeem trong messages.yml thiếu dấu ngoặc kép mở đầu trước thẻ dark_gray. REST API đang bật trên cổng 1025 cần được chặn tường lửa để tránh truy cập trái phép. Ngoài ra file TurtleGiftCode-1.0.0.jar bị lỗi đọc descriptor nên cần kiểm tra lại tính toàn vẹn file jar trên máy chủ.
