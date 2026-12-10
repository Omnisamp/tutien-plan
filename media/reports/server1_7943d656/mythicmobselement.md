# Kênh Báo Cáo Plugin: MythicMobsElement (server1_7943d656)

- **Mã kênh (Unit ID)**: `mythicmobselement`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Hệ thống Nguyên tố Quái vật / Hỗ trợ Combat Ngũ Hành (MythicMobs Element Tagging)
- **Trạng thái**: plugin_dir_only (chỉ có thư mục cấu hình, không có tệp JAR plugin)

## 1. Vai Trò & Tóm Tắt
Thư mục cấu hình còn sót lại hoặc cấu hình tham chiếu cho hệ thống gắn biến nguyên tố quái vật MythicMobs (tiền tố MME_*), không có tệp JAR thực thi trên server1_7943d656.

## 2. Dùng Cho Việc Gì Trong Gameplay
Định nghĩa bảng ánh xạ tên biến nguyên tố tiền tố MME_ cho quái vật MythicMobs trong hệ thống chiến đấu Tu Tiên / MMORPG. Tuy nhiên, trên server1_7943d656 không có tệp JAR của MythicMobsElement mà chỉ còn thư mục cấu hình, nên thư mục này hiện chỉ đóng vai trò cấu hình tham chiếu hoặc dư thừa từ plugin cũ, trong khi toàn bộ logic đọc biến MME_* để hiển thị biểu tượng nguyên tố và tính +30% sát thương khắc hệ thực tế đang do LeDatDMGIndicator đảm nhiệm.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Thư mục plugins/MythicMobsElement chỉ chứa duy nhất 1 tệp config.yml (235 bytes), khai báo danh sách 7 nguyên tố và tên biến MythicMobs tương ứng dưới khóa Elements:.
- FIRE: khai báo biến MME_FIRE.
- ICE: khai báo biến MME_ICE.
- EARTH: khai báo biến MME_EARTH.
- WIND: khai báo biến MME_WIND.
- LEAF: khai báo biến MME_LEAF.
- THUNDER: khai báo biến MME_THUNDER.
- WATER: khai báo biến MME_WATER.
- Không có cấu hình chỉ số kháng/yếu, sát thương cộng thêm, tỷ lệ rơi đồ, menu, hay tin nhắn nào bên trong plugins/MythicMobsElement/config.yml.

## 4. Lệnh & Quyền Chính
- Không có lệnh hay quyền (permission) nào được cấu hình trong plugins/MythicMobsElement/config.yml vì thư mục này không có tệp JAR plugin đi kèm (jar_name: null, jar_descriptor: null).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương (crate), menu GUI, shop, hay thế giới riêng nào được cấu hình trong MythicMobsElement. Các quái vật MythicMobs thực tế có gắn biến MME_* trên server thuộc 3 nhóm sau:
- Quái Hộ Vệ Rương Thế Giới (plugins/MythicMobs/mobs/tutien_lootchest_guardians.yml): TuTien_HoVe_Bac1 - Mộc Linh Hộ Vệ (MME_LEAF: 1, cấp 15, máu 220), TuTien_HoVe_Bac2 - Huyền Thiết Chiến Khôi (MME_EARTH: 1, cấp 30, máu 480), TuTien_HoVe_Bac3 - Kim Giáp Hộ Pháp (MME_KIM: 1, cấp 50, máu 950), TuTien_HoVe_Bac4 - Thái Cổ Trấn Thủ (MME_FIRE: 1, cấp 75, máu 2200).
- Boss Thế Giới (plugins/MythicMobs/mobs/tutien_world_bosses.yml): hac_long_vuong - Hắc Long Vương (MME_FIRE: 1, cấp 85, máu 15000), cuu_u_ma_de - Cửu U Ma Đế (MME_AM: 1, cấp 90, máu 18000), thien_hoa_co_thu - Thiên Hỏa Cổ Thụ (MME_FIRE: 1, cấp 95, máu 20000), boss_the_gioi - Thái Cổ Lôi Đế (MME_THUNDER: 1, cấp 99, máu 22000).
- Quái Spawner Bí Cảnh (plugins/MythicMobs/mobs/tutien_dungeon_spawner_mobs.yml): 29 quái phân theo hệ Âm - MME_AM (AmHon, BachCot, CuongThi, HacQuyTuong, HuyetBuc, HuyetDoi, HuyetPhapSu, HuyetTocLinh, HuyetTocCongTuoc), Lôi - MME_THUNDER (DienQuangThu, LoiLinh, LoiNguyenTo, LoiUng), Thổ - MME_EARTH (GauRung, NhamThachQuai), Mộc - MME_LEAF (HoTinh, NhenKhongLo, RanDoc, SoiHoang), Hỏa - MME_FIRE (HoaTinhLinh, HoaYeu, QuyLua, ViemMaTuong, ViemXa), Băng - MME_ICE (BangLang, BangTinhLinh, BangGiapTuong, HanQuy, TuyetNhan).

## 6. Liên Kết Hệ Sinh Thái Plugin
- MythicMobs: Các tệp mob trong plugins/MythicMobs/mobs/ dùng mục Variables với các biến tiền tố MME_ (giá trị 1) để gán hệ nguyên tố cho quái, bao gồm cả 2 biến mở rộng MME_AM và MME_KIM ngoài 7 biến trong MythicMobsElement/config.yml. Ghi chú ở dòng 4 tệp tutien_dungeon_spawner_mobs.yml nêu rõ các biến MME_* được gắn cho LeDatDMGIndicator.
- LeDatDMGIndicator: Trực tiếp đọc các biến MME_* trên quái MythicMobs qua mục elemental (mythicmobs-variable-prefix: MME_, scale-bonus: 0.30). LeDatDMGIndicator định nghĩa 9 nguyên tố (FIRE, ICE, EARTH, WIND, LEAF, THUNDER, WATER, AM, KIM) kèm cơ chế khắc hệ +30% sát thương: FIRE khắc KIM, EARTH khắc FIRE, LEAF khắc EARTH, AM khắc LEAF, KIM khắc AM.
- MythicLib: Tệp plugins/MythicLib/elements.yml cũng khai báo hệ nguyên tố cho người chơi gồm FIRE (Hỏa), ICE (Hàn [Thủy]), EARTH (Thổ), WIND (Kim), THUNDER (Thunder), WATER (Thủy), DARKNESS (Âm), LIGHTNESS (Dương) và LEAF (Mộc), sử dụng kỹ năng nội bộ mythiclib:* và có sự lệch tên với LeDatDMGIndicator (ví dụ WIND ở MythicLib là Kim còn ở LeDatDMGIndicator là Phong).

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu tệp JAR thực thi (plugin_dir_only): MythicMobsElement không có JAR trong thư mục plugins/, nghĩa là plugin này không được nạp khi server Purpur 1.21.11 khởi động. Nếu không có nhu cầu cài lại JAR của MythicMobsElement, nên dọn bỏ thư mục cấu hình thừa này để tránh gây nhầm lẫn khi vận hành.
- Lệch đồng bộ danh sách nguyên tố: plugins/MythicMobsElement/config.yml chỉ khai báo 7 biến (MME_FIRE, MME_ICE, MME_EARTH, MME_WIND, MME_LEAF, MME_THUNDER, MME_WATER), thiếu hoàn toàn MME_AM và MME_KIM đang được gắn cho nhiều quái MythicMobs (như Cửu U Ma Đế, Kim Giáp Hộ Pháp, AmHon, HuyetTocCongTuoc) và đang được xử lý bởi LeDatDMGIndicator.
- Rủi ro lệch tên nguyên tố giữa MythicLib và LeDatDMGIndicator: Trong plugins/MythicLib/elements.yml, khóa WIND được đặt tên hiển thị là Kim, trong khi ở LeDatDMGIndicator/config.yml thì WIND là Phong và KIM là nguyên tố riêng (MME_KIM). Điều này dễ gây sai lệch giữa tên hiển thị trên trang bị/kỹ năng người chơi (MythicLib/MMOItems) với logic khắc hệ khi đánh quái (LeDatDMGIndicator).
- 4 nguyên tố chưa có luật khắc hệ: Trong LeDatDMGIndicator/config.yml, các nguyên tố ICE (MME_ICE), WIND (MME_WIND), THUNDER (MME_THUNDER), WATER (MME_WATER) không cấu hình dòng counters, dẫn đến các quái dùng MME_ICE và MME_THUNDER (như Boss Thái Cổ Lôi Đế hoặc nhóm quái Băng và Lôi trong Bí Cảnh) hiện không tham gia vòng khắc hệ +30% sát thương.
