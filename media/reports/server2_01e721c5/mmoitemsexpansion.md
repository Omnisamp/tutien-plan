# Kênh Báo Cáo Plugin: MMOItemsExpansion (server2_01e721c5)

- **Mã kênh (Unit ID)**: `mmoitemsexpansion`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `MMOItemsExpansion-1.0-SNAPSHOT.jar`
- **Nhóm chức năng**: Plugin tùy chỉnh mở rộng hiển thị lore trang bị MMOItems (Custom MMOItems Lore Addon)
- **Trạng thái**: Đang hoạt động qua file cấu hình lore-format.yml trong snapshot, tuy nhiên metadata file JAR bị lỗi khi trích xuất và có một số điểm lệch cấu hình với MMOItems và Nexo hiện tại.

## 1. Vai Trò & Tóm Tắt
Plugin addon mở rộng định dạng lore cho MMOItems (MMOItemsExpansion-1.0-SNAPSHOT.jar, 2012690 bytes), chịu trách nhiệm gắn nhãn đánh giá phẩm chất chỉ số roll (sát thương, máu tối đa), icon banner theo bậc và biểu tượng trạng thái có thể sử dụng lên trang bị.

## 2. Dùng Cho Việc Gì Trong Gameplay
Mở rộng và làm giàu thông tin tooltip/lore cho trang bị MMOItems trong gameplay TuTien Skyblock: giúp người chơi nhận biết nhanh độ hiếm (banner), tình trạng đủ điều kiện sử dụng hay không (dấu tick xanh hoặc dấu chéo đỏ), và đặc biệt là đánh giá chất lượng chỉ số roll ngẫu nhiên (phần trăm sát thương và máu tối đa so với ngưỡng tối đa của trang bị theo thang bậc từ C đến SS và Thần). Tính năng này hỗ trợ trực tiếp vòng lặp săn trang bị, rèn đúc (forge), giao dịch và nâng cấp đồ trong server RPG.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- File cấu hình duy nhất trong thư mục dữ liệu: plugins/MMOItemsExpansion/lore-format.yml (1370 bytes).
- banner: khai báo banner.icon bằng ký tự CJK mã U+9116 (dùng làm glyph banner trong resource pack) và banner.tiers gồm 5 bậc màu legacy là DEFAULT (&f), COMMON (&7), RARE (&b), EPIC (&5), LEGENDARY (&6).
- damage-rarity (enabled: true, separator: ''): hiển thị nhãn đánh giá phẩm chất roll ngay trước dòng lore attack-damage của MMOItems dựa trên tỷ lệ phần trăm giữa sát thương roll thực tế và giá trị tối đa đã cấu hình. Gồm 6 bậc: divine (hiển thị chữ Thần mã U+795E trong ngoặc đơn, min-percent 90, màu <#87b5ff>), ss ((SS), min-percent 85, màu <#F8F85C>), s ((S), min-percent 65, màu <#ffde26>), a ((A), min-percent 60, màu <#d485ff>), b ((B), min-percent 40, màu <#0078d7>), c ((C), min-percent 0, màu &7).
- max-health-rarity (enabled: true, separator: ''): hiển thị nhãn đánh giá phẩm chất cho chỉ số MAX_HEALTH gốc được roll trên trang bị, dùng chung 6 bậc (divine, ss, s, a, b, c), ngưỡng min-percent (90, 85, 65, 60, 40, 0) và bảng màu giống hệt damage-rarity.
- can-use: định nghĩa ký hiệu trạng thái điều kiện sử dụng trang bị, với true là màu xanh lá &a kèm dấu tick (U+2714) và false là màu đỏ &c kèm dấu chéo (U+2718).

## 4. Lệnh & Quyền Chính
- Không có dữ liệu lệnh và quyền hạn trong snapshot do bộ trích xuất JAR báo lỗi 'unpack requires a buffer of 32 bytes' (toàn bộ trường descriptor_type, name, version, main, commands, permissions_count đều là null hoặc 0). Không có file cấu hình nào khác ngoài lore-format.yml để xác minh lệnh reload hay quyền quản trị.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không cấu hình vật phẩm, rương (crate), menu GUI, cửa hàng (shop), quái vật hay thế giới riêng trong plugin này. Dữ liệu chỉ gồm duy nhất file quy định định dạng lore plugins/MMOItemsExpansion/lore-format.yml với 4 nhóm cấu hình: banner, damage-rarity, max-health-rarity, can-use.

## 6. Liên Kết Hệ Sinh Thái Plugin
- MMOItems: can thiệp trực tiếp vào lore của trang bị MMOItems, cụ thể là tier banner, dòng attack-damage, dòng MAX_HEALTH và chỉ báo điều kiện sử dụng (can-use). Bảng màu hex trong damage-rarity và max-health-rarity trùng khớp với hệ màu các bậc phẩm chất trong plugins/MMOItems/item-tiers.yml (DAOPHAM <#87b5ff>, THANPHAM <#F8F85C>, CUCPHAM <#ffde26>, THUONGPHAM <#d485ff>, TRUNGPHAM <#0078d7>, PHAMPHAM &7).
- MMOItems/language/stats.yml: dòng attack-damage bắt đầu bằng một khoảng trắng và biểu tượng kiếm đỏ, kết hợp với separator rỗng trong MMOItemsExpansion để chèn nhãn đánh giá vào trước dòng chỉ số.
- Nexo và Resource Pack: trường banner.icon dùng ký tự Unicode U+9116 nhưng kiểm tra thư mục plugins/Nexo/glyphs không thấy khai báo nào tham chiếu tới mã ký tự này.
- TuTienLoreFix: cùng tồn tại trên server (plugins/TuTienLoreFix/config.yml, refresh-period-ticks: 100, icons.enabled: true) để cập nhật tên và icon trang bị MMOItems, tạo nguy cơ xử lý chồng chéo lên lore hoặc metadata vật phẩm.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi trích xuất descriptor JAR ('unpack requires a buffer of 32 bytes') cho thấy file MMOItemsExpansion-1.0-SNAPSHOT.jar (khoảng 1.92 MB) có thể bị hỏng, cắt cụt hoặc đóng gói bất thường, cần kiểm tra lại tính toàn vẹn và plugin.yml/paper-plugin.yml trên server thật, đồng thời kiểm tra vì sao dung lượng JAR lên tới hơn 2 MB dù chỉ có 1 file cấu hình 1.37 KB.
- Thiếu đồng bộ tier với MMOItems: banner.tiers chỉ khai báo 5 tier (DEFAULT, COMMON, RARE, EPIC, LEGENDARY) với màu legacy, trong khi plugins/MMOItems/item-tiers.yml thực tế sử dụng tới 16 tier (thêm SUPREME, MASTERFUL, MYTHIC, TRASH, PHAMPHAM, HAPHAM, TRUNGPHAM, THUONGPHAM, CUCPHAM, TIENPHAM, THANPHAM, DAOPHAM) và màu của RARE/EPIC/LEGENDARY trong MMOItems (&a, &9, &e) cũng khác với banner.tiers (&b, &5, &6). Các tier tu tiên mới có thể bị rơi về màu mặc định hoặc không hiển thị đúng banner.
- Rủi ro lỗi hiển thị glyph banner.icon (U+9116): không tìm thấy ánh xạ cho ký tự này trong plugins/Nexo/glyphs hay MMOItems. Nếu resource pack không định nghĩa font cho U+9116, người chơi sẽ thấy chữ Hán thô hoặc ô vuông lỗi trên lore trang bị.
- Trộn lẫn định dạng màu legacy (&7, &a, &c) và hex MiniMessage (<#87b5ff>) trong cùng lore-format.yml: nếu bộ parser của plugin chỉ hỗ trợ một chuẩn cho từng mục (ví dụ can-use hoặc tier c), chuỗi màu có thể bị in thô ra tooltip.
- Khoảng phân bổ ngưỡng roll chưa đều: trong cả damage-rarity và max-health-rarity, bậc A chỉ chiếm 5% (60-64%), trong khi bậc B (40-59%) và S (65-84%) chiếm 20%, còn bậc SS (85-89%) cũng chỉ 5%. Ngoài ra việc dùng separator rỗng kết hợp ký hiệu U+2714, U+2718 và chữ U+795E cần kiểm tra hiển thị thực tế với client Bedrock (Geyser-Spigot) và font resource pack.
- Nguy cơ xung đột lore với TuTienLoreFix và MMOItems: server đang chạy song song MMOItems, MMOItemsExpansion và TuTienLoreFix (quét sửa lore/icon định kỳ 100 ticks), cần kiểm tra thứ tự cập nhật lore để tránh bị ghi đè hoặc nhân đôi nhãn đánh giá trên trang bị.
