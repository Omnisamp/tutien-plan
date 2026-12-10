# Kênh Báo Cáo Plugin: ExcellentCrates (server2_01e721c5)

- **Mã kênh (Unit ID)**: `excellentcrates`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `ExcellentCrates-6.6.1.jar`
- **Nhóm chức năng**: Hệ thống Rương Gacha & Phần thưởng (Crates / Rewards)
- **Trạng thái**: Đang hoạt động với 21 rương và 18 chìa khóa đã cấu hình chuyên sâu theo chủ đề Tu Tiên, nhưng phát hiện một số lỗi sai lệch tỷ lệ rơi do gán nhầm Rarity và tồn tại file rương/chìa chưa khớp hoàn chỉnh.

## 1. Vai Trò & Tóm Tắt
Plugin quản lý toàn bộ hệ thống Rương Gacha (Crates), Chìa khóa ảo/vật lý, Giao diện xem trước (Preview), Hoạt ảnh quay thưởng, Mốc tích lũy và Bảo hiểm lượt quay trên server Tu Tiên Skyblock.

## 2. Dùng Cho Việc Gì Trong Gameplay
ExcellentCrates là hệ thống quay thưởng (Gacha) và phân phối tài nguyên trung tâm của server Tu Tiên Skyblock. Người chơi dùng chìa khóa ảo (nhận qua sự kiện, vote, cửa hàng /shopxu, /sk) hoặc chìa khóa vật lý (mua bằng Cổ Thạch tại Bí Cảnh) để mở các loại rương nhận Ấn Bí Cảnh, Lò Luyện Khí, Lửa Thần, Phi Kiếm, Linh Thú, Skin Hồn Phiên, Ngọc Khảm, Đan Dược, Công thức chế tạo, Phiếu Linh Thạch và Phiếu Giảm Giá /pshop. Ngoài ra plugin còn đóng vai trò rương mở ngẫu nhiên cho các vật phẩm sự kiện và dược liệu.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Tổng quan tệp cấu hình: 21 file rương (crates/*.yml), 18 file chìa khóa (keys/*.yml), 7 file menu xem trước (previews/*.yml), 2 file giao diện mở rương (ui/crate_open_amount.yml, ui/crate_open_costs.yml), 8 cấu hình hiệu ứng quay (openings/*), 1 file rương đầu người (head-crates.yml), 1 file giao diện mốc mở (milestones.yml), 7 file ngôn ngữ (lang/*.yml, dùng lang_en.yml đã Việt hóa theo văn phong Tu Tiên).
- Lưu trữ & Vận hành (engine.yml, config.yml): dùng SQLite (data.db) với tiền tố bảng excellentcrates, cache người chơi offline 300 giây, lưu trễ 1 giây; ghi log mở rương ra file (dd/MM/yyyy HH:mm:ss), tắt log console.
- Cơ chế mở rương (config.yml): bật mở hàng loạt (MassOpening: true, giữ Shift khi click, tối đa 6 rương/lần), bật Milestones, bật Hologram tầm nhìn 24 block (5 mẫu: tien_duyen, block, linh_nguyen, default, event), chống spam xem trước (Preview_Cooldown: 2500 ms), đẩy lùi khi thiếu điều kiện (Block_Pushback Y -0.4, Multiply -1.25). Toàn bộ 21 rương đều dùng animation csgo (trượt 9 ô ngang trong 3 hàng, cho phép skip trong 40 tick đầu).
- Bảo hiểm & Mốc mở rương: 5 rương Gacha chính tại spawn bật Guarantee-Commands ở mốc 36 lượt (Rolls: 36) để cộng điểm bảo hiểm qua plugin turtletop (baoHiemKhiDan, baoHiemHoaThan, quayHomHonPhien, baoHiemKiemTien, baoHiemLinhThu). Riêng rương linh_nguyen dùng Milestones mở 3 lần (không lặp lại) nhận thưởng material_linh_nguyen_10_netherite.
- Hiệu ứng thị giác 3D & Particle: 7 rương (block, hoa_than, honphien_skin, kiem_bay, ky_tran, linh_nguyen, linh_thu) bật ModelEngine để hiển thị mô hình rương 3D (coffre_1 đến coffre_5, thp_skin_crate) kèm hiệu ứng hạt (sphere, spiral, vortex, beacon, helix).

## 4. Lệnh & Quyền Chính
- Lệnh chính của plugin (engine.yml): /crates, /ecrates, /excellentcrates, /crate, /case, /cases.
- Lệnh con được khai báo trong lang/lang_en.yml: editor (mở GUI chỉnh rương), drop, dropkey, open, openfor, give, key (give, take, set, show, giveall), preview, resetcooldown, menu.
- Lệnh tích hợp từ menu xem trước Ấn Bí Cảnh (previews/an_bicanh1.yml - an_bicanh6.yml): người chơi chạy tutiencore:an mua <1-6>, tutiencore:an mo <1-6>, tutiencore:an tudunghop <1-6>.
- Lệnh hệ thống được ExcellentCrates gọi khi trả thưởng hoặc kích hoạt bảo hiểm: an reward %player_name% <MA_AN>, turtletop add %player_name% <TEN_MOC> 1, luyenkhi give %player_name% <LOAI_LO> 1, mmoitems give / mi give, turtlepet give %player_name% <2|3>, pet give %player_name% <rank> 1, pet giveremoveskin %player_name% 1.
- Quyền hạn chi tiết trong JAR không trích xuất được do lỗi đọc descriptor từ file ExcellentCrates-6.6.1.jar (unpack requires a buffer of 32 bytes). Toàn bộ 21 rương trong crates/*.yml đều đang đặt Permission_Required: false.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Nhóm 6 Rương Ấn Bí Cảnh tại thế giới Dungeon (dùng chìa vật lý an_bicanh1-6, template preview riêng có nút Mua chìa 40 Cổ Thạch, Mở hòm, Tự dung hợp; 7 mức thưởng từ 1 sao đến 6 sao+ với tỷ lệ lần lượt 50%, 25%, 13%, 7%, 3.5%, 1.2%, 0.3%):
- an_bicanh1 (Hòm Ấn Yêu Thú Lâm, tọa độ -26,78,-99,Dungeon): Lâm Lang Cổ Ấn [1] đến [6+].
- an_bicanh2 (Hòm Ấn Âm Hồn Động, tọa độ 223,81,-831,Dungeon): U Minh Trấn Hồn Ấn [1] đến [6+].
- an_bicanh3 (Hòm Ấn Hoả Diễm Sơn, tọa độ -1169,84,-112,Dungeon): Xích Diễm Phần Thiên Ấn [1] đến [6+].
- an_bicanh4 (Hòm Ấn Băng Phong Cốc, tọa độ 4004,64,4005,Dungeon): Băng Phong Huyền Ấn [1] đến [6+].
- an_bicanh5 (Hòm Ấn Huyết Nguyệt Đàn, tọa độ 4994,64,4995,Dungeon): Huyết Nguyệt Ma Ấn [1] đến [6+].
- an_bicanh6 (Hòm Ấn Lôi Đình Tháp, tọa độ 5995,63,5995,Dungeon): Cửu Tiêu Lôi Long Ấn [1] đến [6+].
- Nhóm Rương Gacha chính tại thế giới spawn (dùng chìa ảo Virtual: true):
- block (Khí Đan Tiên Rương, -33,61,-47,spawn, ModelEngine coffre_3, bảo hiểm 36 lượt baoHiemKhiDan): 56 phần thưởng gồm Lò Luyện Khí từ Phàm Cấp 1-5 đến Thần Cấp 1-15, Phiếu Linh Thạch 50K-1M, Đan Dược (Linh Tủy, Vận Mệnh, Huyền Thân), Phiếu Giảm Giá 2%/5%/10%. Tỷ lệ nhóm cao nhất là Phiếu Linh Thạch 50K (~45.15%) và 100K (~22.57%).
- hoa_than (Hỏa Thần Bảo Rương, -33,61,-55,spawn, ModelEngine coffre_4, bảo hiểm 36 lượt baoHiemHoaThan): 28 phần thưởng gồm 10 Lửa Thần Mythic (~0.79% mỗi loại), 10 Lửa Thần Legendary (~2.06% mỗi loại), Phiếu Linh Thạch 50K-1M, Phiếu Giảm Giá 2%/5%/10%.
- kiem_bay (Kiếm Tiên Bí Tàng, -32,61,-59,spawn, ModelEngine coffre_1, bảo hiểm 36 lượt baoHiemKiemTien): 19 phần thưởng gồm Thanh Phong Linh Kiếm, Trấn Hải Định Ba Kiếm, Hạ Cẩm Huyền Kiếm, U Minh Huyết Kiếm, 6 Ngự Kiếm BT (Thanh Phong, Hàn Sương, Tử Lôi, Xích Long, Huyền Nguyệt, Thái Hư), Phiếu Linh Thạch, Phiếu Giảm Giá.
- linh_nguyen (Linh Nguyên Bảo Rương, -32,61,-43,spawn, ModelEngine coffre_5, Milestone 3 lượt): 58 phần thưởng gồm 12 loại quặng x64 (từ Phàm Quặng đến Thần Quặng), 2 cấp Pet (rank 2, 3), hơn 30 công thức đan dược, Phiếu Giảm Giá.
- linh_thu (Linh Thú Thần Rương, -34,61,-51,spawn, ModelEngine coffre_2, bảo hiểm 36 lượt baoHiemLinhThu): 34 phần thưởng gồm Pet rank B/A/S/SS/SSS, 11 Skin Pet thường, 7 Skin Pet VIP (0.041% mỗi skin VIP), Phiếu Linh Thạch, Phiếu Giảm Giá.
- honphien_skin (Hồn Phiên Bí Tàng, -30,61,-39,spawn, ModelEngine thp_skin_crate, bảo hiểm 36 lượt quayHomHonPhien): 10 Skin Tôn Hồn Phiên gồm Phàm Mộc (32.85%), Thanh Trúc (20%), Xích Sa (16%), Bạch Cốt (13%), U Minh (10%), Huyết Sát (7%), Lôi Ngục (0.5%), Băng Phách (0.5%), Cửu U (0.1%), Thái Sơ Vạn Hồn (0.05%).
- nguyet_hoi_tien_mon (Nguyệt Hội Tiên Môn, -24,60,-46,spawn): 59 phần thưởng sự kiện Trung Thu 2026 (nguyên liệu làm bánh x64, Bánh Trung Thu các phẩm, trang bị bộ Thu Đăng, Quế Hoa, Nguyệt Hoa, Nhẫn Thỏ Ngọc, Vọng Nguyệt Tiên Kiếm, Nguyệt Ảnh Song Nhận, Quảng Hàn Tiên Trượng, bộ giáp Nguyệt Quang và Nguyệt Cung Tiên Y, Mảnh Đế Binh, Mảnh Lửa Thần Limited, Phiếu Giảm Giá).
- vote (Rương Vote, -30,61,-63,spawn, dùng key_vote): 9 phần thưởng gồm Hạ Cẩm Huyền Kiếm (~0.082%), Vân Tài Đan (~6.17%), Tĩnh Tu Đan (~6.17%), 2 Skin Tôn Hồn Phiên (Ngọc Ấn Đồng Tâm ~3.70%, Tinh Kỳ Hội Tụ ~1.10%), Thiên Bút Lưu Tinh (~0.55%), Phiếu Linh Thạch 50K (~37.01%) và 2 bản sao Tinh Hoa Hồng Mông Tinh (tổng ~45.23%).
- Nhóm Rương chưa gắn vị trí block (Block.Positions rỗng) & Rương không cần chìa (CostOptions rỗng):
- ky_tran (Kỳ Trân Bảo Rương, có chìa ky_tran, ModelEngine coffre_4, chưa đặt block): 25 phần thưởng gồm Gem Khảm Thượng Phẩm (~11.21%/viên) và Cực Phẩm (~2.74%/viên), các Nhẫn (Thiên Nguyên, Phá Quân, Hỗn Nguyên Linh, Hỗn Độn Chiến, Tiên Vũ, Cửu Thiên Huyền), 5 loại đan dược, Dụng Cụ Tháo Skin Pet (~1.37%), Phiếu Giảm Giá.
- ruong_van_co_tri_an (Vạn Cổ Tri Ân [Event], có chìa ruong_van_co_tri_an, chưa đặt block): 25 phần thưởng gồm 4 mảnh Thanh Long Giáp (~0.039%/mảnh), Nhẫn Phá Quân/Hỗn Độn Chiến Event, TICKETBOSSEVENT (~2.59%), Hoa Linh Nguyên Cực, Hung Linh Cốt Cực, Phiếu Linh Thạch 100K-500K, Gem Thượng/Cực Phẩm, Phiếu Giảm Giá.
- banhtrungthu (Bánh Trung Thu Ngẫu Nhiên, không CostOptions, không block): 6 loại bánh trung thu từ Hạ Phẩm (~39.39%) đến Bá Khí (~0.22%).
- duoc_lieu_hoi_luu (Hòm Dược Liệu Hồi Lưu, không CostOptions, không block): 12 dược liệu (~4.55%/loại) và Phiếu Giảm Giá 2%/5%/10%.
- duoc_lieu_hoi_luu_so_cap (Hòm Dược Liệu Hồi Lưu Sơ Cấp, không CostOptions, không block): 4 dược liệu (~7.14%/loại) và Phiếu Giảm Giá 2%/5%/10%.
- hac_than_duoc_lu (Hắc Thần Dược Lô, không CostOptions, không block dù có file keys/hac_than_duoc_lu.yml): 8 mục gồm dược liệu hiếm/thần, Linh Uẩn x8, Yêu Đan x2, Hồi Nguyên Đan 3h, Phiếu Giảm Giá.
- linh_thu_so_cap (Hòm Linh Thú Sơ Cấp, không CostOptions, không block): 6 hộp linh thú Sơ Cấp và hạng D (x1/x5/x10) cùng Phiếu Giảm Giá.
- Chìa khóa dư thừa và Rương đầu người (head-crates.yml):
- keys/huyet_nguyet_ma_le.yml (Chìa Huyết Nguyệt Ma Lễ): tồn tại file key nhưng không có rương tương ứng trong crates/.
- head-crates.yml: khai báo 1 rương đầu người linh_thu_dai tại thế giới Dungeon tọa độ 5918.21, 60.0, 6005.12 (20 bước animation).
- Menu giao diện (ui/, previews/, milestones.yml): previews/default.yml và an_bicanh1-6.yml dùng generic_9x5 (21 ô thưởng), ui/crate_open_amount.yml và ui/crate_open_costs.yml dùng generic_9x3, milestones.yml dùng generic_9x3 với 4 ô mốc (10,12,14,16).

## 6. Liên Kết Hệ Sinh Thái Plugin
- MMOItems (mmoitems / mi): cung cấp phần lớn vật phẩm thưởng vật lý và lệnh trao như MATERIAL (quặng, dược liệu, phiếu giảm giá /pshop, mảnh đế binh, mảnh lửa thần), CONSUMABLE (Phiếu Linh Thạch 50K-1M, công thức đan dược RECIPE_*, TICKETBOSSEVENT, hộp linh thú), DAN_DUOC / DAN_DUOC_CONSUMABLE, LUA_THAN (Lửa Thần Mythic và Legendary), FLY_SWORD (Phi Kiếm và Ngự Kiếm), PET_SKIN, SKIN_TON_HON_PHIEN, GEM_STONE, ACCESSORY, ARMOR, SWORD, STAVE, STAFF, DAGGER, NGUYENLIEUEVENT, DUNGEON_SEAL (làm icon preview).
- TuTien / TuTienCore: menu preview an_bicanh1-6 gọi trực tiếp tutiencore:an mua/mo/tudunghop và các phần thưởng ấn gọi lệnh an reward %player_name% <MA_AN>; rương block gọi luyenkhi give để trao Lò Luyện Khí.
- TurtleTop & Hệ thống Pet (turtlepet / pet): lệnh turtletop add ghi nhận điểm bảo hiểm 36 lượt của 5 rương; rương linh_nguyen dùng turtlepet give; rương linh_thu và ky_tran dùng pet give và pet giveremoveskin.
- ModelEngine, PacketEvents/ProtocolLib & Nexo: ModelEngine dựng mô hình 3D cho 7 rương; Hologram dùng packet nội bộ của ExcellentCrates kết hợp font custom tt_gui:icons; giao diện previews/*.yml dùng model nexo:tile (CustomModelData 1000).
- PlaceholderAPI & Shop khác: sử dụng %excellentcrates_keys_<id>%, %excellentcrates_guarantee_command_remaining_<id>%; hologram và thông báo liên kết tới các lệnh /baohiem, /sk, /shopxu, /pshop.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi nghiêm trọng về cân bằng tỷ lệ rơi do trộn Rarity cục bộ (local) và toàn cục (global): Trong 5 rương chính (block, hoa_than, kiem_bay, linh_nguyen, linh_thu), các vật phẩm chính dùng Rarity cục bộ (phampham 50, hapham 25, thuongpham 10, cucpham 8, tienpham 2, thanpham 0.5), nhưng phần thưởng phiếu_giảm_giá_2 lại gán global rarity nguyethoi_trungpham (trọng số 15.0) và phiếu_giảm_giá_10 gán global nguyethoi_thanpham (0.25). Điều này đẩy tỷ lệ rơi thực tế của riêng Phiếu Giảm Giá 2% lên tới 13.54% - 13.80% ở cả 5 rương, cao hơn tổng tỷ lệ của nhóm Thượng Phẩm và Cực Phẩm.
- Lỗi tỷ lệ cực lớn ở rương sự kiện nguyet_hoi_tien_mon: Toàn bộ vật phẩm sự kiện dùng nhóm Rarity nguyethoi_* (tổng trọng số phần hiếm rất thấp), nhưng riêng phiếu_giảm_giá_5 lại gán nhầm global rarity tienpham (trọng số 20.0), khiến Phiếu Giảm Giá 5% chiếm tới 26.73% tỷ lệ rơi thực tế của cả rương sự kiện.
- Lỗi trùng lặp phần thưởng ở Rương Vote (vote.yml): Vật phẩm Tinh Hoa Hồng Mông Tinh bị cấu hình lặp 2 lần dưới hai ID là tinh_hoa_hồng_mông_tinh (rarity nguyethoi_hapham, trọng số 25) và tinh_hoa_hồng_mông_tinh_1 (rarity thuongpham, trọng số 30), khiến vật phẩm này chiếm tổng cộng 45.23% tỷ lệ rơi của Rương Vote.
- Rủi ro lỗ hổng kinh tế tại Milestones của linh_nguyen.yml: Mốc mở 3 lần (Openings: 3) trả thưởng trực tiếp material_linh_nguyen_10_netherite (64x MATERIAL:NETHERITE, vốn chỉ có tỷ lệ quay thường 0.07%). Nếu không phải chủ đích test hoặc tân thủ, người chơi mới chỉ cần 3 chìa Linh Nguyên là nhận ngay 1 stack Netherite.
- Rủi ro lệch lệnh trao Pet ở linh_thu.yml: Các phần thưởng pet_rank_b và pet_rank_a truyền ký tự Unicode small-caps vào lệnh (pet give %player_name% ʙ 1 và ᴀ 1), trong khi pet_rank_ss truyền số 6 (pet give %player_name% 6 1). Cần kiểm tra thực tế plugin Pet có nhận đúng đối số Unicode này hay không để tránh rơi thưởng hụt.
- File key/crate mồ côi và thiếu vị trí block: File keys/huyet_nguyet_ma_le.yml không có rương tương ứng; keys/hac_than_duoc_lu.yml tồn tại nhưng rương hac_than_duoc_lu.yml lại để CostOptions rỗng; hai rương ky_tran và ruong_van_co_tri_an có key và thưởng hoàn chỉnh nhưng chưa gắn tọa độ block (Block.Positions rỗng). Một số key như huyet_nguyet_ma_le, nguyet_hoi_tien_mon và CostOption của block.yml còn sót tên tiếng Anh thô trong NBT/tên hiển thị (Huyet_nguyet_ma_le Key, block Key).
- Rác dữ liệu và khả năng tương thích dữ liệu cũ: Thư mục plugins/ExcellentCrates chứa 6 file .backup, 1 thư mục backups và 1 file .log (tổng dung lượng thư mục thấy được ~30.3 MB) cần dọn dẹp định kỳ; đồng thời bật Synchronize: true trong config.yml dù engine.yml đang dùng SQLite (dư thừa vì đồng bộ chỉ có tác dụng với MySQL). File ExcellentCrates-6.6.1.jar lỗi đọc descriptor trong snapshot nên chưa xác minh được permission node nội bộ.
