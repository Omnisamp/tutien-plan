# Kênh Báo Cáo Plugin: LeDatPrettyEnchants (server1_7943d656)

- **Mã kênh (Unit ID)**: `ledatprettyenchants`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `LeDatPrettyEnchants-1.1.1.jar`
- **Nhóm chức năng**: UI/Tooltip & Hiển thị Phù phép (Packet-only Enchantment Lore Formatter)
- **Trạng thái**: Đang hoạt động (Active) - formatting.enabled: true, debug: false, phối hợp với LeDatTooltips và MMOItems.

## 1. Vai Trò & Tóm Tắt
LeDatPrettyEnchants (LeDatPrettyEnchants-1.1.1.jar, 29569 bytes) là plugin tiện ích hiển thị giao diện chỉ số vật phẩm (packet-only tooltip formatter) trên server server1_7943d656. Plugin chỉ can thiệp ở tầng packet gửi xuống client để chuyển đổi các dòng phù phép cấp cao (>= 11) thành chữ số La Mã đẹp mắt qua MiniMessage, thay thế chuỗi thô enchantment.level.x của vanilla.

## 2. Dùng Cho Việc Gì Trong Gameplay
Giải quyết lỗi hiển thị khó đọc của Minecraft vanilla khi trang bị Tu Tiên / MMORPG được nâng cấp vượt cấp vanilla (từ cấp 11 trở lên, Minecraft mặc định hiện chuỗi thô như enchantment.level.15 thay vì số La Mã đẹp). Plugin giúp người chơi đọc rõ chỉ số phù phép cấp cao (như Protection XV, Sharpness XX) trên vũ khí, giáp, công cụ và Enchanted Book mà không làm thay đổi dữ liệu vật phẩm gốc, đồng thời an toàn với các custom item dùng enchant ẩn để tạo hiệu ứng phát sáng.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Cấu hình gốc (config-version: 2, debug: false) bật formatting.enabled: true để định dạng lại dòng phù phép theo kiểu Chữ số La Mã qua packet-only mode, không sửa trực tiếp dữ liệu NBT/Component gốc của vật phẩm.
- Ngưỡng kích hoạt formatting.min-level-to-format: 11 - Chỉ khi vật phẩm có ít nhất 1 phù phép đạt cấp >= 11 thì plugin mới render lại toàn bộ danh sách phù phép của vật phẩm đó.
- Giới hạn số La Mã formatting.max-roman-level: 3999 - Chuyển cấp phù phép sang chữ số La Mã; nếu vượt quá 3999 thì tự động quay về số thường để tránh lore quá dài.
- formatting.render-all-enchants-when-triggered: true - Khi vật phẩm đã chạm ngưỡng >= 11, plugin định dạng luôn cả các phù phép cấp thấp hơn trên cùng vật phẩm đó.
- formatting.include-stored-enchantments: true - Hỗ trợ định dạng cả phù phép lưu trữ bên trong Sách Phù Phép (Enchanted Book).
- formatting.respect-existing-hide-enchants: true - Giữ nguyên trạng thái ẩn nếu vật phẩm gốc đã có cờ HIDE_ENCHANTS, tránh làm lộ phù phép giả dùng để tạo hiệu ứng phát sáng (glow) cho custom item.
- formatting.hide-vanilla-enchants: true và formatting.blank-line-after-enchants: true - Ẩn dòng enchant vanilla gốc (như enchantment.level.xxx) trên bản sao packet bằng ItemFlag.HIDE_ENCHANTS/HIDE_STORED_ENCHANTS, chèn dòng phù phép tùy chỉnh lên trên lore gốc và thêm 1 dòng trống ngăn cách.
- Mẫu hiển thị MiniMessage: formatting.format dùng '<gray>{name} {level}</gray>' cho phù phép thường và formatting.curse-format dùng '<red>{name} {level}</red>' cho lời nguyền (Curse), dùng placeholder unparsed {name} và {level}.
- Cơ chế bảo vệ packet-only (safety): force-hide-vanilla-enchant-tooltip: true (ép ẩn tooltip vanilla ngay cả khi tắt hide-vanilla-enchants) và strip-previous-packet-lore: true (gỡ bỏ khối lore do plugin tạo trước đó nếu packet bị xử lý lặp nhiều lần, chống lặp dòng như Protection XV).
- Hiệu năng (performance): line-cache-size-soft-limit: 4096 - Lưu cache Component theo cặp enchant, cấp độ và định dạng, được dọn sạch khi reload.
- Bộ map tên 42 phù phép vanilla trong enchant-names (hỗ trợ key dạng PROTECTION, protection hoặc minecraft:protection), bao gồm cả phù phép mới của phiên bản 1.21 như Density, Breach, Wind Burst.
- Đa ngôn ngữ và định dạng: messages.yml (config-version: 1) là bản fallback/tham chiếu; runtime chính sử dụng LeDatPlatform LanguageService với languages/vi_VN.yml và languages/en_US.yml (language-version: 5), prefix '[PrettyEnchants]' tô màu hex <#75FA93>.

## 4. Lệnh & Quyền Chính
- Lệnh /prettyenchants help: Hiển thị danh sách trợ giúp lệnh (khai báo trong languages/vi_VN.yml và languages/en_US.yml).
- Lệnh /prettyenchants reload: Tải lại config.yml và các tệp ngôn ngữ, đồng thời xóa bộ nhớ đệm line-cache.
- Lệnh /prettyenchants refresh [player]: Gửi lại dữ liệu túi đồ (resend inventory) cho bản thân hoặc người chơi chỉ định để cập nhật tooltip ngay lập tức, có thời gian hồi lệnh commands.refresh-cooldown-seconds là 2 giây.
- Quyền hạn (Permissions): Tệp jar LeDatPrettyEnchants-1.1.1.jar (29569 bytes) gặp lỗi khi trích xuất descriptor (unpack requires a buffer of 32 bytes) nên chưa xác minh được tên permission node cụ thể trong plugin.yml/paper-plugin.yml; tuy nhiên các tệp ngôn ngữ có xác nhận kiểm tra quyền (no-permission) và giới hạn lệnh cho người chơi (player-only).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có menu GUI, rương (crate), shop, quái vật, thế giới hay vật phẩm tùy chỉnh riêng trong thư mục plugins/LeDatPrettyEnchants (chỉ có 4 tệp YAML cấu hình và ngôn ngữ).
- Danh sách 42 phù phép được ánh xạ tên trong config.yml (enchant-names): Protection, Fire Protection, Feather Falling, Blast Protection, Projectile Protection, Respiration, Aqua Affinity, Thorns, Depth Strider, Frost Walker, Curse of Binding, Soul Speed, Swift Sneak, Sharpness, Smite, Bane of Arthropods, Knockback, Fire Aspect, Looting, Sweeping Edge, Efficiency, Silk Touch, Unbreaking, Fortune, Power, Punch, Flame, Infinity, Luck of the Sea, Lure, Loyalty, Impaling, Riptide, Channeling, Multishot, Quick Charge, Piercing, Mending, Curse of Vanishing, Density, Breach, Wind Burst.

## 6. Liên Kết Hệ Sinh Thái Plugin
- LeDatPlatform: Runtime ngôn ngữ của LeDatPrettyEnchants phụ thuộc vào LeDatPlatform LanguageService; LeDatPlatform/config.yml cấu hình mặc định language.default: vi_VN, language.version.current: 5, autoload: true và save-missing-bundled: true.
- LeDatTooltips và MMOItems: Trong plugins/LeDatTooltips/config.yml (dòng 28) ghi rõ đã tắt page-one.stats.enabled (false) và modules.enchant-lore.enabled (false) vì MMOItems kết hợp LeDatPrettyEnchants đã render đầy đủ thông tin trang bị ở Trang 1.
- Hệ thống xử lý Packet (ProtocolLib / PacketEvents hoặc pipeline packet của server): Plugin vận hành theo mô hình packet-only, phối hợp trong cùng pipeline packet với các plugin sửa tooltip khác như LeDatTooltips nhờ có safety.strip-previous-packet-lore.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu thông tin descriptor từ tệp JAR: Trình trích xuất báo lỗi 'unpack requires a buffer of 32 bytes' đối với LeDatPrettyEnchants-1.1.1.jar (plugin.yml/paper-plugin.yml, depend, permissions_count không đọc được), cần kiểm tra trực tiếp trong JAR nếu muốn đối chiếu tên permission node và phụ thuộc khai báo.
- Ngưỡng min-level-to-format: 11 khiến trang bị chỉ có phù phép cấp <= 10 vẫn hiển thị theo kiểu vanilla mặc định; đây là chủ đích giảm tải xử lý packet cho đồ thường, nhưng sẽ tạo sự khác biệt màu sắc/vị trí dòng phù phép giữa đồ cấp thấp (dưới 11) và đồ cấp cao (>= 11).
- Chưa khai báo tên cho custom enchant (nếu server có thêm phù phép ngoài 42 enchant vanilla trong enchant-names): Nếu có custom enchant level >= 11 từ plugin khác, nếu không bổ sung key vào enchant-names hoặc không có fallback tốt, tên có thể hiện dạng key thô hoặc phụ thuộc vào cơ chế fallback trong code Java.
- Tương tác với LeDatTooltips: Hiện tại LeDatTooltips đã tắt modules.enchant-lore và page-one.stats để nhường cho LeDatPrettyEnchants + MMOItems. Nếu admin bật lại enchant-lore trong LeDatTooltips mà không kiểm tra thứ tự packet, có thể gây xung đột hoặc trùng lặp lore dù đã có safety.strip-previous-packet-lore.
- Chuỗi phân cách trong languages/vi_VN.yml và languages/en_US.yml ở mục help đang dùng ký tự gạch ngang Unicode dài trong game; không ảnh hưởng logic nhưng cần lưu ý khi chuẩn hóa font/UI pack nếu client không hỗ trợ ký tự đó.
