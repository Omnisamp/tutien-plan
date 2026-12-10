# Kênh Báo Cáo Plugin: TurtleTrade (server2_01e721c5)

- **Mã kênh (Unit ID)**: `turtletrade`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `TurtleTrade-1.0.0.jar`
- **Nhóm chức năng**: Kinh tế và Giao dịch người chơi (Player-to-Player Trading)
- **Trạng thái**: Đang hoạt động với bộ cấu hình 4 file YAML đã Việt hóa; tuy nhiên file TurtleTrade-1.0.0.jar gặp lỗi phân tích descriptor (unpack requires a buffer of 32 bytes) và một số cấu hình giữa config.yml, gui.yml, messages_vi.yml chưa đồng bộ hoàn toàn.

## 1. Vai Trò & Tóm Tắt
Plugin giao dịch người chơi với người chơi (P2P trade) tùy biến cho hệ sinh thái Turtle/TuTien trên Purpur 1.21.11, hỗ trợ giao diện GUI tiếng Việt tích hợp glyph Nexo và khóa giao dịch đồ luyện khí TuTienForge.

## 2. Dùng Cho Việc Gì Trong Gameplay
TurtleTrade đảm nhiệm hệ thống giao dịch trực tiếp hai chiều (P2P) giữa hai người chơi trên server TuTien Skyblock, giúp trao đổi vật phẩm an toàn qua giao diện rương 54 slot với cơ chế hai bước xác nhận và đếm ngược 5 giây, đồng thời ngăn chặn giao dịch vật phẩm luyện khí từ TuTienForge để giữ cân bằng tiến trình tu luyện.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Ngôn ngữ hoạt động: language: vi, sử dụng bộ thông báo trong messages_vi.yml và giao diện trong gui.yml.
- Quy trình yêu cầu và thời gian chờ: yêu cầu hết hạn sau 60 giây (request-expiry: 60), mở GUI xác nhận yêu cầu (trade-request-gui-enabled: true), thời gian đếm ngược xác nhận giao dịch 5 giây (confirm-seconds: 5), cooldown chống spam 1 phút sau khi hoàn thành hoặc từ chối giao dịch (post-trade-cooldown-minutes: 1).
- Phạm vi giao dịch: bật allow-long-distance-trade: true (vô hiệu hóa giới hạn max-distance: 10.0) và allow-cross-world-trade: true (cho phép giao dịch xuyên thế giới).
- Tương tác và chống gian lận cơ bản: bật shift-click-trade: true, prevent-inventory-full: true (chặn giao dịch nếu túi đồ đầy), disallow SPECTATOR trong disallowed-gamemodes, tắt block-same-ip: false (cho phép giao dịch cùng IP).
- Tự động hủy giao dịch (abort-on): hủy ngay khi người chơi di chuyển (move: true), tương tác (interact: true), chạy lệnh (command: true), thoát game hoặc đổi thế giới.
- Bảo vệ vật phẩm luyện khí: block-tutienforge-items: true, tự động chặn và hủy giao dịch nếu phát hiện vật phẩm từ TuTienForge. Danh sách blacklisted-items và blacklisted-worlds hiện để trống ([]).
- Thông báo và âm thanh: bật trade-summaries: true (tóm tắt vật phẩm/tiền tệ sau giao dịch), bật broadcast.enabled: true (thông báo toàn server khi hai người hoàn thành giao dịch), bật update-notifier: true, định dạng số mode: 0, cấu hình đầy đủ 9 hiệu ứng âm thanh (ENTITY_EXPERIENCE_ORB_PICKUP, ENTITY_PLAYER_LEVELUP, ENTITY_VILLAGER_NO, UI_BUTTON_CLICK).

## 4. Lệnh & Quyền Chính
- /trade <player>: Gửi yêu cầu giao dịch cho người chơi khác (có hỗ trợ Shift + Click vào người chơi khi shift-click-trade bật).
- /trade accept <player>: Chấp nhận yêu cầu giao dịch đang chờ từ người chơi đó.
- /trade deny <player>: Từ chối yêu cầu giao dịch từ người chơi đó.
- /trade toggle [player]: Bật hoặc tắt trạng thái nhận yêu cầu giao dịch của bản thân hoặc người chơi khác.
- /trade reload: Tải lại cấu hình plugin (config.yml, gui.yml, file ngôn ngữ).
- Lưu ý về permission: File TurtleTrade-1.0.0.jar bị lỗi đọc jar_descriptor (unpack requires a buffer of 32 bytes) nên không trích xuất được danh sách permission node cụ thể từ plugin.yml; theo tài liệu TuTienCore/gameplay.md, quyền dùng /trade được mở khóa từ rank Đạo Sĩ (Trúc Cơ+).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu Trade Request GUI (trade-request-gui trong gui.yml): tiêu đề '&8Yêu Cầu Giao Dịch', kích thước 27 slot, nền GRAY_STAINED_GLASS_PANE. Slot 10: LIME_WOOL ('CHẤP NHẬN', glyph tt_gui_click). Slot 13: PAPER ('<glyph:tt_gui_info> Yêu Cầu Giao Dịch', lore 'Từ: {player}'). Slot 16: RED_WOOL ('TỪ CHỐI', glyph tt_gui_click).
- Menu Trade GUI (trade-gui trong gui.yml): tiêu đề '&8Giao dịch với {player}', kích thước 54 slot. Slot 0: GOLD_INGOT ('Đề nghị của bạn', hiển thị {count} vật phẩm). Slot 1 đến 17 (17 ô): khu vực đặt vật phẩm của bạn. Slot 18 đến 26: hàng ngăn cách dùng BLACK_STAINED_GLASS_PANE. Slot 27: GOLD_INGOT ('Đề nghị của {player}', hiển thị {count} vật phẩm). Slot 28 đến 44 (17 ô): khu vực hiển thị vật phẩm của đối phương. Slot 46: nút xác nhận của bạn, đổi giữa RED_WOOL ('<glyph:tt_gui_confirm> ĐANG CHỜ') và LIME_WOOL ('<glyph:tt_gui_confirm> SẴN SÀNG', đếm ngược {cooldown}s với glyph tt_gui_time). Slot 49: PAPER ('Trạng thái giao dịch', hiển thị {p1}: {s1} và {p2}: {s2}). Slot 52: trạng thái xác nhận của đối phương, đổi giữa RED_WOOL ('ĐANG CHỜ') và LIME_WOOL ('SẴN SÀNG'). Các slot 45, 47, 48, 50, 51, 53 lấp đầy bằng GRAY_STAINED_GLASS_PANE.
- Block gui dự phòng trong config.yml: vẫn giữ bộ cấu hình tiếng Anh (filler GRAY_STAINED_GLASS_PANE, separator BLACK_STAINED_GLASS_PANE, your-offer/their-offer GOLD_INGOT, status-paper PAPER, ready-wool/confirm-button/player1-confirm/player2-confirm LIME_WOOL, waiting-wool/player1-waiting/player2-waiting RED_WOOL, tất cả custom-model-data: 0).
- Tiền tệ và vật phẩm đặc biệt: messages.yml và messages_vi.yml có các chuỗi 'currency-selector-title: Chọn Tiền Tệ', 'summary-currencies', 'summary-currency-line' nhưng trong config.yml và gui.yml không có slot chọn tiền tệ hay danh sách loại tiền tệ được cấu hình. Không có danh sách rương (crate), quái vật (mob) hay tỷ lệ drop nào thuộc phạm vi plugin này.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Nexo: gui.yml sử dụng các glyph custom thuộc font tt_gui:icons khai báo trong Nexo/glyphs/tutien_gui.yml gồm tt_gui_info, tt_gui_click, tt_gui_confirm, tt_gui_time.
- TuTienForge: có cơ chế kiểm tra và chặn riêng vật phẩm luyện khí qua cấu hình block-tutienforge-items: true kèm thông báo trade-aborted-tutienforge và trade-blocked-tutienforge-item.
- DeluxeMenus (shopkey.yml, shopxu.yml): lore của vật phẩm quà tặng trong Shop Key và Shop Xu hướng dẫn người chơi sử dụng /trade và /ah để chuyển quà.
- TuTienCore (gameplay.md): quy định rank Đạo Sĩ (cảnh giới Trúc Cơ+) được sử dụng lệnh /trade trong hệ thống phân cấp rank.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi đọc metadata file JAR: jar_descriptor báo 'unpack requires a buffer of 32 bytes', khiến công cụ kiểm toán không đọc được plugin.yml (main class, depend, softdepend, commands, permissions). Cần kiểm tra toàn vẹn file plugins/TurtleTrade-1.0.0.jar trên server thật để loại trừ nguy cơ file JAR bị hỏng hoặc đóng gói bất thường.
- Rủi ro farm clone và chuyển đồ qua tài khoản phụ: cấu hình block-same-ip: false đi kèm allow-long-distance-trade: true và allow-cross-world-trade: true cho phép nhiều tài khoản cùng IP đứng ở bất kỳ đâu hoặc khác thế giới vẫn giao dịch được với nhau, dễ bị lợi dụng để gom quà từ shopkey/shopxu hoặc tài nguyên event về nick chính.
- Chồng chéo cấu hình GUI giữa config.yml và gui.yml: config.yml vẫn giữ nguyên khối gui tiếng Anh (Your Offer, READY, WAITING) trong khi gui.yml dùng tiếng Việt đầy đủ slot. Nếu không xóa hoặc ghi chú rõ phần thừa trong config.yml, admin dễ sửa nhầm file mà không thấy thay đổi trong game.
- Không đồng nhất định dạng màu và tiền tệ chưa hoàn thiện: config.yml/messages_vi.yml trộn lẫn Kyori MiniMessage (<gold>, <glyph:...>) với mã màu legacy (&8, &r&f, &e). Dòng trade-gui-title trong messages_vi.yml đặt '&8Giao dịch với &8{player}' làm tên người chơi bị tối màu nếu được gọi thay cho gui.yml. Ngoài ra, messages_vi.yml có thông báo Chọn Tiền Tệ và tóm tắt tiền tệ nhưng gui.yml không có slot hay nút chọn tiền tệ.
- Danh sách cấm thế giới và vật phẩm đang để trống: blacklisted-worlds: [] và blacklisted-items: [] chưa chặn các thế giới đặc thù (như ngục TuTienJail hoặc dungeon) và chưa chặn các vật phẩm nhiệm vụ/vật phẩm khóa ngoài TuTienForge.
- Lỗi câu chữ trong messages_vi.yml: khóa toggle-other-enabled bị lặp cụm từ ('Yêu cầu giao dịch {player} có thể nhận yêu cầu giao dịch!') cần biên tập lại cho tự nhiên và rõ nghĩa hơn.
