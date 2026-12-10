# Kênh Báo Cáo Plugin: ShopGUIPlus-SellGUI (server2_01e721c5)

- **Mã kênh (Unit ID)**: `shopguiplus-sellgui`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `ShopGUIPlus-SellGUI-1.1.8-all.jar`
- **Nhóm chức năng**: Kinh tế - Giao diện bán nhanh & Thị trường biến động (SellGUI / Dược Các)
- **Trạng thái**: Đang hoạt động với cấu hình tùy chỉnh TuTien (Cảnh báo: có xung đột lệnh /sellgui với EconomyShopGUI, lỗi đọc JAR descriptor và tồn đọng nhiều file backup/log)

## 1. Vai Trò & Tóm Tắt
ShopGUIPlus-SellGUI-1.1.8-all.jar là phiên bản fork/tùy chỉnh riêng của addon ShopGUIPlus-SellGUI (tác giả gốc Mackenzie Molloy) dành cho hệ sinh thái TuTien Skyblock, được Việt hóa thành Dược Các (Giám Định Linh Vật). Thay vì chỉ là rương bán nhanh đồ vanila qua ShopGUIPlus, plugin này được mở rộng thành sàn giao dịch biến động giá theo KG cho vật phẩm Linh Dược (MMOItems) và quy đổi thành Linh Thạch, tích hợp thưởng VIP của TuTienCore.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trong gameplay TuTien Skyblock, plugin đóng vai trò là kênh tiêu thụ chính cho tài nguyên nông nghiệp tu tiên (Linh Dược). Người chơi trồng lúa, cà rốt, khoai tây trên đảo hoặc đi hầm ngục để thu hoạch Linh Dược có chỉ số trọng lượng (KG), theo dõi thông báo biến động giá thị trường mỗi 10 phút (dao động từ 2 đến 15 Linh Thạch/KG), chọn thời điểm giá cao để dùng /sellgui hoặc menu Linh Thạch quy đổi thành tiền tệ Linh Thạch, kết hợp buff VIP để tối đa hóa lợi nhuận.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Thị trường Linh Dược biến động theo chu kỳ (options.linh_duoc.market): Bật tính năng định giá động với giá gốc base_value = 2, giá tối thiểu minimum = 2, giá tối đa maximum = 15 (Linh Thạch mỗi KG), độ biến động volatility = 5, cập nhật mỗi 10 phút (update_minutes: 10), làm tròn 2 chữ số thập phân (decimals: 2).
- Thông báo biến động giá toàn server (market.broadcast): Tự động gửi bản tin DƯỢC CÁC THÔNG CÁO mỗi khi giá cập nhật, hiển thị {market_price} mỗi KG, xu hướng {trend} (Đang tăng, Đang giảm, Ổn định), thời gian cập nhật kế tiếp {next_update}, kèm âm thanh BLOCK_AMETHYST_BLOCK_CHIME (volume 0.7, pitch 1.2).
- Thưởng giá bán theo cấp VIP (options.linh_duoc.vip-sell-bonus): Bật 10 mốc tăng phần trăm giá bán từ 5.0% (vip1) đến 400.0% (vip10) dựa trên quyền tutiencore.vip.1 đến tutiencore.vip.10.
- Đơn vị tiền tệ tùy chỉnh (options.currency): Sử dụng Linh Thạch với icon <glyph:linhthach_icon>, định dạng hiển thị '{icon} {value} {name}'.
- Phản hồi giao dịch và nhật ký: Bật receipt_type = 1 (hóa đơn DƯỢC PHIẾU / DƯỢC PHIẾU QUY ĐỔI), bật sell_titles (tiêu đề +{earning}), bật action_bar_msgs, bật show_item_damage, tắt làm tròn/rút gọn số (rounded_pricing: false, remove_trailing_zeros: false, abbreviate_numbers: false). Âm thanh sự kiện gồm open (BLOCK_CHEST_OPEN), success (ENTITY_VILLAGER_CELEBRATE), failed (ENTITY_VILLAGER_HURT). Ghi nhật ký giao dịch transaction_log theo định dạng yyyy/MM/dd HH:mm:ss.

## 4. Lệnh & Quyền Chính
- /sellgui (quyền: sellgui.use): Mở giao diện Dược Các (54 ô) để đặt vật phẩm/Linh Dược và đóng túi để bán. Được gọi trực tiếp từ nút linhduoc (slot 23) trong DeluxeMenus/gui_menus/linhthach_menu.yml và quảng cáo trong thông báo mỗi 10 phút.
- /sellgui reload (quyền: sellgui.reload): Nạp lại file config.yml mà không cần khởi động lại server (hiện thông báo Đã nạp lại thiên thư định giá).
- /sellgui dump (quyền: sellgui.debug): Xuất thông tin cấu hình và môi trường server lên paste để hỗ trợ debug.
- Quyền VIP nhận thưởng giá bán (tích hợp TuTienCore): tutiencore.vip.1 (+5.0%), tutiencore.vip.2 (+10.0%), tutiencore.vip.3 (+20.0%), tutiencore.vip.4 (+30.0%), tutiencore.vip.5 (+50.0%), tutiencore.vip.6 (+70.0%), tutiencore.vip.7 (+100.0%), tutiencore.vip.8 (+150.0%), tutiencore.vip.9 (+250.0%), tutiencore.vip.10 (+400.0%).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Menu DƯỢC CÁC - Giám Định (54 ô, rows: 6, tiêu đề 'DƯỢC CÁC - Giám Định'): Hàng trên gồm slot 0 và 8 là LIME_STAINED_GLASS_PANE (tên DƯỢC CÁC, slot 0 có hướng dẫn đặt vật phẩm bên dưới và đóng giao diện để bán); slot 1, 2, 3, 5, 6, 7 là GREEN_STAINED_GLASS_PANE trang trí; slot 4 là EMERALD (tên GIÁM ĐỊNH LINH VẬT) hiển thị {market_price} mỗi KG, {trend}, {next_update}, công thức Tổng = Giá x KG x số lượng và cảnh báo hoàn trả vật phẩm không hợp lệ.
- Khu vực giao dịch và hàng dưới (rows: 6): 36 ô từ slot 9 đến 44 dùng để đặt Linh Dược/linh vật cần bán. Hàng dưới gồm slot 45, 46, 47, 48, 50, 51, 52, 53 là BLACK_STAINED_GLASS_PANE trang trí; slot 49 là GOLD_INGOT (tên ĐÓNG ĐỂ BÁN) hướng dẫn đóng giao diện để nhận Linh Thạch vào túi.
- Vật phẩm giao dịch chính: Linh Dược (MMOItems ID: MATERIAL.LINH_DUOC, vật liệu gốc GLOW_BERRIES), tính giá theo chỉ số KG của vật phẩm, giá sàn 2 - giá trần 15 Linh Thạch/KG. Nếu túi đồ đầy khi hoàn trả vật phẩm không hợp lệ, vật phẩm sẽ rơi xuống chân người chơi (inventory_full). Không cho phép giao dịch nếu gamemode không hợp lệ (gamemode_not_allowed).

## 6. Liên Kết Hệ Sinh Thái Plugin
- MMOItems & TuTienCore: Bán vật phẩm MATERIAL.LINH_DUOC (GLOW_BERRIES, tên Linh Dược, tier HAPHAM trong MMOItems/item/material.yml). Người chơi farm nông sản (lúa, cà rốt, khoai tây) hoặc đi RozenDungeon để nhặt Linh Dược có trọng lượng KG (chỉ số LINH_DUOC_DROP_RATE và LINH_DUOC_BUFF_KG_DROP trên cuốc như PHAM_LINH_CUOC), sau đó đem đến /sellgui quy đổi theo công thức Tổng = Giá x KG x số lượng.
- TuTienCore (Quyền VIP): Cung cấp 10 mốc quyền tutiencore.vip.1 đến tutiencore.vip.10 để nhận hệ số thưởng giá bán từ +5% đến +400% trong Dược Các.
- DeluxeMenus (linhthach_menu.yml): Nút linhduoc ở slot 23 mô tả cơ chế farm ra linh dược có KG và chạy lệnh [player] sellgui để mở trực tiếp menu bán hàng.
- Essentials: Đồng bộ đơn vị tiền tệ Linh Thạch với ký hiệu <glyph:linhthach_icon> (trong Essentials/config.yml dòng 836).
- ShopGUIPlus: Plugin nền của addon này, hiện có thư mục ShopGUIPlus/ với 12 file shop (allblocks.yml, banners.yml, blocks.yml, blocks12.yml, brewing.yml, corals.yml, farmfood.yml, flowers.yml, misc.yml, mobdrops.yml, ores.yml, wood.yml).
- EconomyShopGUI: Cũng đang được cài trên server và cấu hình lệnh /sellgui (sellgui: true, sellgui-commands: ['sellgui']), tạo điểm giao thoa/xung đột trực tiếp về lệnh.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Xung đột lệnh nghiêm trọng với EconomyShopGUI: Trong plugins/EconomyShopGUI/config.yml (dòng 1275, 1291-1292), sellgui đang được bật (sellgui: true) và đăng ký alias 'sellgui'. Trong khi đó commands.yml của server chỉ chuyển hướng /sell sang economyshopgui:sellall, không có alias xử lý /sellgui. Vì tên EconomyShopGUI đứng trước ShopGUIPlus-SellGUI theo thứ tự chữ cái, lệnh /sellgui khi gõ hoặc gọi từ DeluxeMenus có nguy cơ bị EconomyShopGUI chiếm quyền nếu không tắt sellgui trong EconomyShopGUI hoặc gán rõ namespace trong commands.yml.
- Tồn tại song song hai plugin Shop lớn (ShopGUIPlus và EconomyShopGUI): Dữ liệu snapshot cho thấy cả ShopGUIPlus lẫn EconomyShopGUI đều có mặt trên server, dễ gây trùng lặp kinh tế và nhầm lẫn cho admin khi chỉnh giá. Cần kiểm tra xem ShopGUIPlus có còn được dùng cho vật phẩm khác hay chỉ tồn tại làm thư viện nền cho ShopGUIPlus-SellGUI.
- Lỗi đọc metadata file JAR (jar_descriptor): Công cụ trích xuất báo lỗi 'unpack requires a buffer of 32 bytes' đối với file ShopGUIPlus-SellGUI-1.1.8-all.jar (613,654 bytes), không đọc được plugin.yml, depend, softdepend hay danh sách lệnh/quyền gốc. Cần kiểm tra trực tiếp tính toàn vẹn của file JAR trên server hoặc mã nguồn bản fork để đảm bảo không bị hỏng cấu trúc zip hoặc chứa mã độc/backdoor.
- Rủi ro lạm phát kinh tế từ cấu hình market và VIP: Giá trần maximum = 15 gấp 7.5 lần giá gốc/sàn (base_value = 2, minimum = 2), kết hợp volatility = 5 khiến giá nhảy rất mạnh trong ngắn hạn (nhiều file .bak-volatility4 chứng tỏ đã phải chỉnh nhiều lần). Ngoài ra vip10 tăng tới +400.0% (nhân 5 lần giá trị); nếu người chơi tích trữ Linh Dược KG cao và chờ đúng lúc giá chạm đỉnh 15 mới bán thì lượng Linh Thạch bơm ra thị trường sẽ rất lớn.
- Tồn đọng file backup và log chiếm dung lượng lớn: Thư mục plugins/ShopGUIPlus-SellGUI/ có tổng cộng 15 file chiếm 17,796,053 bytes (~17.8 MB), trong đó có 8 file backup tạm thời (.bak-tutien-20260727-232459, .bak-hexfix-20260727-232606, .bak-base5-20260727-232858, .bak-currency-config-20260727-233502, .bak-market-20260727-234034, .bak-market-20260727-234153, .bak-broadcast-20260727-234550, .bak-volatility4-20260728-000232) và 6 file log/lock (.log, .1 đến .4, .lck). Nên dọn dẹp các file .bak và kiểm soát rotation của transaction_log để tránh đầy ổ cứng.
- Thiếu ràng buộc ngưỡng an toàn trong config.yml: Không thấy cấu hình giới hạn số lượng/giá trị tối đa mỗi lần bán, cooldown mở GUI hay lọc thế giới (world blacklist) trong config.yml; mọi kiểm soát chống spam/dupe phụ thuộc hoàn toàn vào logic bên trong file JAR tùy chỉnh.
