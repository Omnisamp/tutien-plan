# Kênh Báo Cáo Plugin: DeluxeTags (server2_01e721c5)

- **Mã kênh (Unit ID)**: `deluxetags`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `DeluxeTags-1.8.3-Release.jar`
- **Nhóm chức năng**: Chat, Danh hiệu và Hiển thị người chơi (Chat Tags & Player Titles)
- **Trạng thái**: Cần sửa lỗi và đồng bộ cấu hình - hoạt động được nhưng có nhiều lỗi thiếu tài nguyên và xung đột thiết lập

## 1. Vai Trò & Tóm Tắt
DeluxeTags phiên bản 1.8.3-Release dung lượng 910623 bytes là plugin quản lý và chọn danh hiệu chat trên server TuTien Skyblock Purpur 1.21.11. Plugin không tự định dạng chat mà cấp dữ liệu qua PlaceholderAPI cho LPC, đồng thời làm kho phần thưởng danh hiệu cho các hệ thống đua Top, GiftCode, Sự kiện và Donate.

## 2. Dùng Cho Việc Gì Trong Gameplay
Cung cấp hệ thống danh hiệu hiển thị trước tên người chơi trên kênh chat nhằm vinh danh thành tích đua Top tuần KOTH, Top tháng gồm Cống Nạp Tiên Đảo, Tu Vi, Tu Luyện, Top 1 Donate tháng 7, 8, 9, sự kiện Vạn Cổ Tri Ân, code ẩn tân thủ và đội ngũ Helper. Người chơi có thể mở menu chọn, đổi hoặc gỡ bỏ danh hiệu đã mở khóa bất kỳ lúc nào.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Cấu hình chung trong plugins/DeluxeTags/config.yml: force_tags: false - không ép buộc đeo tag, check_updates: true - tự động kiểm tra bản cập nhật, legacy_hex: false, papi_chat: true - bật PlaceholderAPI cho chat, format_chat.enabled: false - tắt định dạng chat nội bộ với mẫu '{deluxetags_tag} <%1$s> %2$s', load_tag_on_join: true - tự tải tag từ thư mục userdata khi người chơi vào server.
- Hỗ trợ 4 placeholder của PlaceholderAPI: %deluxetags_identifier%, %deluxetags_tag%, %deluxetags_description%, %deluxetags_amount%, cùng định dạng ngoặc nhọn {deluxetags_...}.
- Danh sách 6 tag đầu tiên trong deluxetags: koth với order 1 hiển thị '&8[#ffde26Vô Thượng Chí Tôn&8]' và mô tả '&cTop 1 KOTH Tuần!', eventVanCoTriAn với order 1 hiển thị ký tự ngôi sao vàng và chữ gradient vàng 'Hạo Nhiên' cùng mô tả '&cTag Event Vạn Cổ Tri Ân', honDonChiTon với order 6 dùng '<glyph:top_1_donate8_hologram>' mô tả Top 1 Donate Tháng 8 của NABOLEHIEU, thienMaTu với order 5 dùng '<glyph:top_1_donate7_hologram>' mô tả Top 1 Donate Tháng 7 của MATILDA, dapthien với order 8 dùng '<glyph:top_1_donate9_hologram_kyarukaryl>' mô tả Top 1 Donate Tháng 9 của KYARUKARYL, tathanthiengioi với order 9 dùng '<glyph:top_1_donate9_hologram_thien1705>' mô tả Top 1 Donate Tháng 9 của THIEN1705.
- Danh sách 6 tag còn lại trong deluxetags: helperTag với order 7 dùng '<glyph:helper_tag>' cho đội ngũ Helper, newbie với order 1 hiển thị '&7Phàm Nhân Vô Danh' mô tả '&7Từ code ẩn', monthly_tiendao với order 50 hiển thị chữ nhỏ 'MINERUA' mã màu '&#4DA3FF' cho Top Cống Nạp Tiên Đảo tháng, lily với order 51 hiển thị một ký tự gạch ngang đặc biệt màu trắng mô tả '&fTag Lily', monthly_tuvi với order 52 hiển thị chữ nhỏ 'MINERUA' mã màu '&#2AF58A' cho Top Tu Vi tháng, monthly_tuluyen với order 53 hiển thị chữ nhỏ 'MINERUA' mã màu '&#2AF58A' cho Top Tu Luyện tháng.
- File plugins/DeluxeTags/messages.yml gồm 72 dòng thông báo cho nhóm lệnh cmd và giao diện gui, toàn bộ đang giữ nguyên tiếng Anh mặc định.

## 4. Lệnh & Quyền Chính
- Lệnh người chơi trong messages.yml: /tags để mở GUI chọn danh hiệu, /tags list để xem danh sách tag khả dụng, /tags select <tagname> để chọn tag đang hoạt động, /tags help để xem hướng dẫn.
- Lệnh quản trị trong messages.yml: /tags set <player> <tag>, /tags clear <player>, /tags create <identifier> <tag>, /tags delete <identifier>, /tags setdesc <identifier> <description>, /tags setorder <identifier> <order>, /tags setdisplay <identifier> <display>, /tags version, /tags reload.
- Quyền sở hữu 12 danh hiệu trong config.yml: deluxetags.tag.koth, deluxetags.tag.eventVanCoTriAn, deluxetags.tag.hondonchiton, deluxetags.tag.thienmatu, deluxetags.tag.dapthien, deluxetags.tag.tathanthiengioi, deluxetags.tag.helpertag, deluxetags.tag.newbie, deluxetags.tag.monthly_tiendao, deluxetags.tag.lily, deluxetags.tag.monthly_tuvi, deluxetags.tag.monthly_tuluyen.
- Quyền được cấp từ plugin khác nhưng chưa khai báo trong config.yml: deluxetags.tag.nguyethoi từ TurtleTop.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm gameplay, rương gacha, thế giới hay quái vật thuộc phạm vi DeluxeTags. Plugin chỉ vận hành một menu Chest GUI kích thước 54 slot tên '&r&fAvailable tags: %deluxetags_amount%'.
- Bố cục GUI trong config.yml: tag_slots từ slot 0 đến 35 dùng NAME_TAG cho hai trạng thái tag_select_item - chọn được và tag_visible_item - chỉ xem không chọn được. divider_item ở slot 36 đến 44 dùng BLACK_STAINED_GLASS_PANE tên rỗng. previous_page ở slot 45 dùng PAPER với '<glyph:tt_gui_previous>'. exit_item ở hai slot 48 và 50 dùng IRON_DOOR với '<glyph:tt_gui_click>'. has_tag_item và no_tag_item dùng chung slot 49 với vật phẩm PLAYER_HEAD để hiển thị tag đang đeo hoặc cho phép click gỡ tag. next_page ở slot 53 dùng PAPER với '<glyph:tt_gui_next>'.

## 6. Liên Kết Hệ Sinh Thái Plugin
- LPC tại plugins/LPC/config.yml: chèn placeholder %deluxetags_tag% ở đầu chuỗi chat-format chung và các group-formats vip8, vip9, vip10 trước cảnh giới TuTien, bang hội và tên người chơi.
- DeluxeMenus tại plugins/DeluxeMenus/gui_menus/main_menu.yml: nút 'tag' ở slot 32 dùng vật phẩm NAME_TAG với tên '<glyph:tt_gui_rank> Danh hiệu', thực thi '[close]' và '[player] tags' để mở menu DeluxeTags.
- TurtleTop tại plugins/TurtleTop/points.yml: trao quyền tạm thời 7 ngày deluxetags.tag.koth cho hạng 1 bảng KOTH tuần và quyền tạm thời 14 ngày deluxetags.tag.nguyethoi cho hạng 1 bảng nguyet-hoi qua LuckPerms.
- TurtleMonthlyTop tại plugins/TurtleMonthlyTop/config.yml: trao quyền tạm thời hàng tháng cho Top 1 đến Top 5 của 3 bảng tribute, tuvi, tuluyen qua LuckPerms cho deluxetags.tag.monthly_tiendao, deluxetags.tag.monthly_tuvi và deluxetags.tag.monthly_tuluyen, thời hạn 20 ngày, riêng hạng 2 ghi 12 ngày.
- TurtleGiftCode tại plugins/TurtleGiftCode/config.yml: mã NedaHirofumi cấp vĩnh viễn quyền deluxetags.tag.newbie qua LuckPerms.
- Nexo tại plugins/Nexo/glyphs/: cung cấp các glyph cho GUI và tag gồm tt_gui_click, tt_gui_next, tt_gui_previous, tt_gui_rank, top_1_donate7_hologram, top_1_donate8_hologram, helper_tag, lily.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu tag nguyethoi trong DeluxeTags: TurtleTop/points.yml thưởng quyền deluxetags.tag.nguyethoi thời hạn 14 ngày cho Top 1 nguyet-hoi nhưng plugins/DeluxeTags/config.yml hoàn toàn không có tag này, khiến người thắng giải có quyền nhưng không có tag để đeo.
- Thiếu 2 glyph trong Nexo cho Top Donate tháng 9: hai tag dapthien và tathanthiengioi gọi '<glyph:top_1_donate9_hologram_kyarukaryl>' và '<glyph:top_1_donate9_hologram_thien1705>', nhưng trong toàn bộ plugins/Nexo/glyphs/ chỉ có đến tháng 7 và tháng 8, không có 2 glyph tháng 9 nên dễ hiển thị chuỗi thô trong chat và menu.
- Xung đột mã màu Hex và sót tên thương hiệu cũ: legacy_hex đặt false nhưng config dùng lẫn lộn '&#4DA3FF', '&#2AF58A' ở các tag monthly, '#FFD700' không có dấu '&' ở eventVanCoTriAn và '&8[#ffde26...]' ở koth, dễ lỗi màu trên 1.21.11. Ba tag monthly vẫn hiển thị chữ 'MINERUA' là tên thương hiệu cũ MineRua.
- Trùng order và lệch quy chuẩn chữ hoa thường của permission: 3 tag koth, eventVanCoTriAn và newbie đều đặt order 1 dễ xung đột thứ tự hoặc lỗi lệnh /tags setorder. Quyền của eventVanCoTriAn giữ chữ hoa 'deluxetags.tag.eventVanCoTriAn' trong khi honDonChiTon, thienMaTu, helperTag chuyển hết sang chữ thường. Tag lily đang dùng ký tự Unicode thô thay vì '<glyph:lily>' đã khai báo trong Nexo/glyphs/tutien_lily.yml.
- Chưa Việt hóa giao diện và thông báo: toàn bộ tiêu đề, tên nút, lore GUI trong config.yml và toàn bộ 72 dòng trong messages.yml vẫn là tiếng Anh mặc định, không đồng bộ với DeluxeMenus và mô tả tag tiếng Việt.
- Lỗi kỹ thuật và vận hành khác: jar_descriptor báo lỗi 'unpack requires a buffer of 32 bytes' khi quét DeluxeTags-1.8.3-Release.jar nên cần kiểm tra lại file JAR và độ tương thích Purpur 1.21.11. Trong TurtleMonthlyTop/config.yml, hạng 2 chỉ nhận tag 12 ngày trong khi hạng 3, 4, 5 nhận 20 ngày. Thư mục plugin còn tồn tại file backup cũ đuôi .tuvi-old-20261201t162117988914z và check_updates đang bật true.
