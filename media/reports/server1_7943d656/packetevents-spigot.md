# Kênh Báo Cáo Plugin: packetevents-spigot (server1_7943d656)

- **Mã kênh (Unit ID)**: `packetevents-spigot`
- **Loại**: `jar_only` | **JAR**: `packetevents-spigot-2.14.0.jar`
- **Nhóm chức năng**: Thư viện xử lý gói tin mạng (Packet API / Hạ tầng cốt lõi)
- **Trạng thái**: Đang cài đặt ở dạng thư viện lõi (jar_only, thiếu dir_report và gặp lỗi đọc descriptor trong snapshot)

## 1. Vai Trò & Tóm Tắt
packetevents-spigot-2.14.0.jar là thư viện xử lý gói tin mạng (Packet API) giữ vai trò hạ tầng cốt lõi cho hàng loạt plugin gameplay, giao diện và chống gian lận trên server Tu Tiên Purpur 1.21.11, dù bản snapshot không ghi nhận thư mục cấu hình riêng.

## 2. Dùng Cho Việc Gì Trong Gameplay
Trên server Tu Tiên / MMORPG Purpur 1.21.11 (server1_7943d656), packetevents-spigot-2.14.0.jar đóng vai trò lớp hạ tầng gói tin mạng (Netty packet pipeline), cho phép các plugin khác đọc, chặn và gửi gói tin Minecraft độc lập với mã nội bộ NMS của từng phiên bản. Trong gameplay thực tế, nó phục vụ hiển thị thanh BossBar cá nhân cho Boss thế giới và phụ bản, ẩn danh tính người chơi (LeDatHideName), định dạng vật phẩm/glyph/dialog của Nexo, căn chỉnh hàng bossbar cho VietHUD, hỗ trợ chống gian lận và hook khu vực farm zone/KOTH.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Tệp thực thi: plugins/packetevents-spigot-2.14.0.jar (kích thước 5,723,413 bytes, phân loại trong snapshot: jar_only).
- Không có thư mục cấu hình riêng (dir_report: null, sample_files: rỗng, config_excerpts: rỗng) trong bản chụp server1_7943d656, cho thấy plugin chưa có cấu hình tùy biến được thu thập hoặc chạy theo thiết lập mặc định.
- Các trường mô tả trong JAR (descriptor_type, name, version, main, authors, depend, softdepend, commands, permissions_count) đều trống hoặc null vì trình trích xuất gặp lỗi "unpack requires a buffer of 32 bytes" (tình trạng chung trên toàn bộ danh sách JAR trong snapshot_index.json).

## 4. Lệnh & Quyền Chính
- Không ghi nhận danh sách lệnh hoặc quyền riêng của packetevents-spigot trong dữ liệu trích xuất do jar_descriptor gặp lỗi "unpack requires a buffer of 32 bytes" và không có thư mục cấu hình plugins/packetevents/ hoặc plugins/packetevents-spigot/ trong snapshot.
- Trong các plugin khác thuộc snapshot, ghi nhận plugin LibsDisguises có khai báo lệnh liên quan là "/libsdisguises updatepacketevents" trong file plugins/LibsDisguises/Translations/messages.yml.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương, tỷ lệ, menu, lệnh hoặc shop nào được khai báo trực tiếp trong packetevents-spigot vì đây là thư viện hạ tầng mạng (kind: jar_only, không có file cấu hình).
- Các đối tượng gameplay thuộc plugin khác có liên kết tới hạ tầng PacketEvents ghi nhận được trong dữ liệu gồm: Boss thế giới hac_long_vuong ([BOSS THE GIỚI] Hắc Long Vương, Level 85, Health 15000, Damage 55, Armor 20) cùng hộ vệ rương kho báu bậc 1..4 và quái phụ bản dùng cơ chế tt_phase_bar; thông báo toast tin nhắn riêng trong LeDatCosmetics (icon WRITABLE_BOOK); và menu mẫu animated_title_inventory.yml của zMenu (size 27, slot 13 là DIAMOND).

## 6. Liên Kết Hệ Sinh Thái Plugin
- LeDatHideName (plugins/LeDatHideName/config.yml): bật nick-v2.enabled: true và presentation.deep-profile: true, đồng thời ghi chú rõ PacketEvents là phụ thuộc bắt buộc (hard dependency, không shade) để vận hành cơ chế ẩn danh tính trên tablist, nametag và profile.
- Nexo (plugins/Nexo/settings.yml): bật Plugin.formatting.packet_events: true và giữ Experimental.packets.disable_netty_injection: false để xử lý định dạng hiển thị qua gói tin cho chat, tablist, bossbar, scoreboard, itemname, lore, customname, villagers, entity_data, dialog và action_bar.
- VietHUD (plugins/VietHUD/START-HERE.md và plugins/VietHUD/config.yml): cơ chế mặc định settings.bossbar-origin: auto dùng PacketEvents theo dõi hàng bossbar thực tế để căn chỉnh HUD không làm lệch bossbar của plugin khác; riêng features.hide-scoreboard-numbers (ẩn cột điểm sidebar cho client 1.20.3+, yêu cầu PacketEvents) hiện đang đặt false.
- MythicMobs và TuTienCore (plugins/MythicMobs/mobs/tutien_world_bosses.yml, tutien_lootchest_guardians.yml, tutien_dungeon_spawner_mobs.yml, skills/tutien_lootchest_and_boss_skills.yml): sử dụng cơ chế tt_phase_bar (chuyển pha 70%/35%) đồng bộ với Personal PacketEvents BossBar cho Boss thế giới, hộ vệ rương kho báu bậc 1..4 và quái phụ bản.
- LeDatAxKoth (plugins/LeDatAxKoth/farm-zones/config.yml): bật hooks.packetevents: true cho hệ thống khu vực farm zone và KOTH.
- LeDatCosmetics (plugins/LeDatCosmetics/config.yml): tính năng thông báo toast tin nhắn riêng (toast.enabled: true) cấu hình toast.packet-events-recovery-delay-ticks: 100.
- TAB (plugins/TAB/config.yml): bật cờ compensate-for-packetevents-bug: true để tương thích và bù lỗi với PacketEvents.
- SynapseAiAnticheat (plugins/SynapseAiAnticheat/config.yml): chạy context-profile: TUTIEN, mode: ENFORCE, phần cấu hình ghi nhận tích hợp với GrimAC, PacketEvents, AdvancedEnchantments và hệ sinh thái LeDat.
- LibsDisguises (plugins/LibsDisguises/configs/libsdisguises.yml): cấu hình NeverUpdatePacketEvents: false để cho phép cập nhật PacketEvents.
- LagFixer (plugins/LagFixer/modules/AFKOptimizer.yml): có module optimize_packets yêu cầu PacketEvents để hủy một số gói tin gửi tới người chơi AFK (CHAT_MESSAGE, PARTICLE, SOUND_EFFECT, v.v.), nhưng hiện đang tắt (enabled: false).
- LeDatClone-Backend (plugins/LeDatClone-Backend/config.yml và config/modes/display-only.yml): nhánh DISPLAY_ONLY yêu cầu PacketEvents để gộp batch ADD/REMOVE player-list (add-remove-batch-size: 128), tuy nhiên server hiện cấu hình mode: REAL_PLAYER nên không kích hoạt nhánh này.
- zMenu (plugins/zMenu/inventories/animated_title_inventory.yml): có file ví dụ title-animation yêu cầu PacketEvents (file mẫu mặc định đi kèm của zMenu).
- LeDatTooltips (plugins/LeDatTooltips/LEDAT_README.txt): dùng PacketEvents để bắt phím F và gửi gói SET_SLOT giả, nhưng tài liệu kỹ thuật xác nhận PacketEvents đã được shade trực tiếp vào JAR của LeDatTooltips.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu cấu hình và metadata JAR trong snapshot: jar_descriptor báo lỗi "unpack requires a buffer of 32 bytes" và không có dir_report, nên chưa thể kiểm chứng trực tiếp các tùy chọn trong plugins/packetevents/ (như kiểm tra cập nhật tự động, bstats, log debug hoặc giới hạn phiên bản) cũng như nội dung plugin.yml/paper-plugin.yml bên trong JAR.
- Chạy song song với ProtocolLib: thư mục plugins/ đang có cả packetevents-spigot-2.14.0.jar lẫn ProtocolLib.jar (plugins/ProtocolLib/config.yml). Việc đồng thời hook vào Netty pipeline trên Purpur 1.21.11 làm tăng độ phức tạp về thứ tự xử lý gói tin, dễ phát sinh xung đột hoặc trễ mạng nếu có plugin can thiệp cùng loại packet, đặc biệt với anticheat (GrimAC, SynapseAiAnticheat) và ViaVersion/ViaBackwards.
- Cờ bù lỗi trên TAB: TAB đang bật compensate-for-packetevents-bug: true, cho thấy từng có tiền lệ cần xử lý tương thích giữa TAB và PacketEvents, cần theo dõi kỹ khi vận hành thực tế trên Purpur 1.21.11.
- Rủi ro tự động cập nhật từ LibsDisguises: cấu hình NeverUpdatePacketEvents: false trong LibsDisguises có thể khiến LibsDisguises tự tải bản cập nhật PacketEvents ngoài ý muốn, dẫn tới lệch phiên bản với các plugin phụ thuộc cứng như LeDatHideName, Nexo, VietHUD hoặc GrimAC. Nên cân nhắc đặt NeverUpdatePacketEvents: true để quản lý phiên bản đồng bộ thủ công.
- Điểm nghẽn phụ thuộc cao: nhiều plugin quan trọng (LeDatHideName phụ thuộc cứng không shade, Nexo, VietHUD, LeDatAxKoth, hệ thống BossBar của MythicMobs/TuTienCore) đều dựa vào PacketEvents. Nếu packetevents-spigot-2.14.0.jar không tương thích hoàn toàn với Purpur 1.21.11-2568-f57bd86 lúc khởi động, nhiều tính năng hiển thị và gameplay sẽ lỗi dây chuyền; cần kiểm tra console log khởi động thực tế để xác nhận trạng thái nạp thành công.
