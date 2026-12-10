# Kênh Báo Cáo Plugin: LiteBans (server1_7943d656)

- **Mã kênh (Unit ID)**: `litebans`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `LiteBans.jar`
- **Nhóm chức năng**: Quản trị hệ thống và kiểm soát vi phạm (Moderation và Punishment Management)
- **Trạng thái**: Đã cài đặt, kết nối MySQL và Việt hóa thông báo cơ bản, nhưng còn thiếu hoàn thiện cấu hình nâng cao và vẫn giữ thương hiệu cũ.

## 1. Vai Trò & Tóm Tắt
Plugin quản trị xử phạt và kỷ luật người chơi LiteBans phiên bản 2.17.2 trên server Tu Tiên (server_name: tutien), kết nối cơ sở dữ liệu MySQL tập trung và vận hành trong mô hình proxy (bungeecord: true).

## 2. Dùng Cho Việc Gì Trong Gameplay
LiteBans (phiên bản 2.17.2) là plugin quản trị kỷ luật và xử lý vi phạm (cấm vĩnh viễn hoặc tạm thời, cấm IP, cấm chat, cảnh cáo, kick, tra cứu lịch sử vi phạm, phát hiện tài khoản phụ qua IP và khóa máy chủ khẩn cấp). Trong gameplay của server Tu Tiên MMORPG (server_name: tutien), plugin này không tạo vật phẩm, rương thưởng, quái vật, thế giới, cửa hàng hay menu GUI riêng, mà đảm nhiệm vai trò giữ gìn môi trường chơi công bằng, ngăn chặn hack hoặc gian lận, kiểm soát spam hoặc ngôn từ vi phạm trên kênh chat và chặn người chơi dùng lệnh nhắn tin riêng để lách lệnh cấm chat.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Đồng bộ mạng proxy và phạm vi máy chủ: bật bungeecord: true, online_mode: true, sync: true, tên cụm server_name: tutien, phạm vi mặc định default_server_scope: '*' (toàn mạng). Tuy nhiên sync_broadcasts, sync_notifications và sync_dupeip_notifications đang tắt (false).
- Cơ sở dữ liệu MySQL tập trung: dùng driver MySQL trỏ tới 11.11.11.20:3306, database s49_litebans, engine InnoDB, tiền tố bảng litebans_, pool 1 đến 3 kết nối, options useSSL=false&serverTimezone=UTC, keepalive 0 seconds, timeout 10 seconds, idle_timeout 1 minute, max_lifetime 30 minutes.
- Hệ thống cấm chat (mutes): đang bật (enabled: true), chặn vượt rào (prevent_bypass: true) và khóa 17 lệnh nhắn tin riêng hoặc thông báo khi bị mute gồm /me, /say, /tell, /whisper, /reply, /pm, /message, /msg, /emsg, /epm, /etell, /ewhisper, /w, /m, /t, /r, /mail send.
- Cảnh cáo và khóa máy chủ: cảnh cáo tự hết hạn sau 7 ngày (warnings.expire_after: 7 days), chưa cấu hình chuỗi hành động tự động (actions: []). Chế độ khóa máy chủ (lockdown) đang bật (enabled: true) và lưu trạng thái qua lần khởi động lại (persist_enabled: true).
- Kiểm tra tài khoản phụ (Alts và DupeIP): tự động cấm alt đang tắt (ban_alts: disabled), nhưng bật cảnh báo khi người chơi trùng IP với tài khoản bị cấm tham gia (dupeip_on_join: true, dupeip_on_banned_account: true, dupeip_scan_limit: 20, dupeip_scan_filter_duration: 7d, dupeip_scan_all_ips: true, ngưỡng dupeip_on_join_threshold: 9999999).
- Mẫu xử phạt (templates.yml): vẫn giữ nguyên 2 mẫu ví dụ mặc định bằng tiếng Anh là Example-Ban-Template (bậc thang 5d, 10d, 30d kèm lệnh /mute $playerName 60d, expire_ladder 90d) và Example-Spam (bậc thang 5s, 12 hours, 5 days, 2 weeks, expire_ladder 30d); warn-templates và kick-templates đang rỗng.
- Việt hóa thông báo (messages.yml): phiên bản 2.17.2 đã được Việt hóa toàn bộ thông báo phạt, kiểm tra phạt, lịch sử, IP và lockdown với định dạng thời gian dd/MM/yyyy HH:mm và lý do mặc định tiếng Việt (Vi phạm quy định máy chủ, Vi phạm quy tắc trò chuyện, Được ân xá, Được gỡ cấm chat, Xóa cảnh cáo). Vẫn còn thương hiệu cũ IS7MC NETWORK và link kháng cáo discord.gg/is7mc.
- Discord Webhook (webhooks.yml): tất cả các sự kiện ban, temp_ban, temp_ipban, ipban, unban, mute, temp_mute, temp_ipmute, ipmute, unmute, warn, unwarn, kick và các bản silent_* đều đặt trạng thái on (chỉ alts: off), nhưng default_webhook đang để trống nên chưa gửi log ra Discord.

## 4. Lệnh & Quyền Chính
- Lệnh xử phạt chính trong messages.yml: /ban, /tempban, /ipban, /tempipban, /unban, /mute, /tempmute, /ipmute, /tempipmute, /unmute, /warn, /unwarn, /kick.
- Lệnh tra cứu và quản lý lịch sử: /checkban, /checkmute, /checkwarn, /history, /warnings, /prunehistory, /staffhistory, /staffrollback, /banlist, /namehistory.
- Lệnh kiểm tra IP, bảo mật và hệ thống: /iphistory, /dupeip, /ipreport, /lastuuid, /geoip, /lockdown (kèm tham số end), /litebans (các lệnh phụ: reload, fix-history, import, allow add|remove|check, reset-database, reset-templates).
- Quyền giới hạn thời hạn phạt (durations.limits): litebans.group.moderator (tempban tối đa 1 month, tempmute 1 month), litebans.group.helper (tempban tối đa 15 days, tempmute 7 days), nhóm other không cần quyền (permission: none, tempban 7 days, tempmute 1 day, cooldown 20 seconds cho ban/kick/mute/warn, cooldown_redo 1 second).
- Quyền mẫu xử phạt và JSON hover: litebans.group.example (trong các mẫu của templates.yml), litebans.json.hover_text (xem nội dung hover text trong thông báo).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm (items), rương quà (crates), menu GUI, thế giới (worlds), quái vật (mobs) hay cửa hàng (shops) nào trong dữ liệu của LiteBans.
- Danh sách 17 lệnh bị chặn khi bị mute trong config.yml: /me, /say, /tell, /whisper, /reply, /pm, /message, /msg, /emsg, /epm, /etell, /ewhisper, /w, /m, /t, /r, /mail send.
- Danh sách template trong templates.yml: ban-templates.Example-Ban-Template (bậc thang 5d, 10d, 30d kèm /mute $playerName 60d, expire_ladder 90d) và mute-templates.Example-Spam (bậc thang 5s, 12 hours, 5 days, 2 weeks, expire_ladder 30d).
- Danh sách hạn mức thời gian phạt và tham số vận hành trong config.yml: moderator (tempban 1 month, tempmute 1 month), helper (tempban 15 days, tempmute 7 days), other (tempban 7 days, tempmute 1 day, cooldown 20 seconds cho ban/kick/mute/warn, cooldown_redo 1 second, console_cooldown 1 second), default_history_limit: 10, banlist_bans_per_page: 5, ipreport_minimum_accounts: 2, notification_throttle_ticks: 12000.

## 6. Liên Kết Hệ Sinh Thái Plugin
- BungeeCord và Proxy: bungeecord: true và sync: true giúp đồng bộ dữ liệu xử phạt xuyên cụm server với định danh server_name: tutien.
- AuthMe: support_authme: true để phối hợp kiểm tra đăng nhập và trạng thái tài khoản qua AuthMe.
- ProtocolLib: use_protocollib: true để can thiệp gói tin chat và ngăn lách luật khi bị cấm chat ở tầng giao thức.
- Plugin phân quyền (như LuckPerms): sử dụng nhóm quyền thông qua permission node litebans.group.moderator và litebans.group.helper; chế độ exempt.use_group_weights đang tắt (false), permit_same_weight: true, exempt_groups và exempt_players đang rỗng.
- Discord Webhook và GeoIP: cấu hình khung webhook ở webhooks.yml nhưng chưa điền URL; GeoIP đang tắt (geoip.enable: false) và license_key vẫn để giá trị giữ chỗ YOUR_LICENSE_KEY.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Rủi ro phân quyền ở nhóm other (Mức độ: Cao): trong config.yml, mục durations.limits.other đặt permission: none nhưng vẫn cho phép tempban: 7 days và tempmute: 1 day với cooldown 20 seconds. Nếu bất kỳ nhóm người chơi nào được cấp nhầm quyền litebans.ban hoặc litebans.mute ngoài nhóm moderator/helper, họ vẫn có thể phạt tới 7 ngày ban hoặc 1 ngày mute. Cần kiểm soát chặt quyền trên LuckPerms và cân nhắc siết lại giới hạn mặc định.
- Nguy cơ sai lệch UUID và IP giữa online_mode: true và support_authme: true (Mức độ: Trung bình): config.yml bật đồng thời bungeecord: true, online_mode: true và support_authme: true. Nếu cụm máy chủ thực tế chạy chế độ offline-mode (cracked) kết hợp AuthMe, việc bật online_mode: true có thể khiến LiteBans tra cứu hoặc xử lý UUID lệch giữa Mojang UUID và offline UUID. Đồng thời ignored_iphistory_servers đang để trống, nên nếu server auth/lobby chưa cấu hình IP forwarding chuẩn sẽ dễ liên kết nhầm người chơi khi quét /dupeip.
- Vô hiệu hóa ngưỡng dupeip và tắt đồng bộ thông báo cụm (Mức độ: Thấp): dupeip_on_join_threshold: 9999999 làm mất tác dụng cảnh báo khi nhiều tài khoản vào chung một IP, còn sync_broadcasts: false và sync_notifications: false khiến thông báo xử phạt hoặc cảnh báo trên server tutien không được phát đồng bộ tới các máy chủ khác trong cùng mạng proxy.
- Tồn đọng thương hiệu cũ IS7MC NETWORK và link Discord cũ (Mức độ: Trung bình): toàn bộ các khung thông báo trong messages.yml vẫn hiển thị tên IS7MC NETWORK và đường dẫn kháng cáo discord.gg/is7mc, không khớp với định danh server Tu Tiên hiện tại. Ngoài ra messages.yml sử dụng nhiều ký tự biểu tượng Unicode trong khung chat và tiêu đề webhook embed.
- Templates và Webhooks chưa hoàn thiện (Mức độ: Thấp): templates.yml vẫn giữ nguyên 2 mẫu mặc định tiếng Anh và chưa có mẫu phạt thực tế cho staff; webhooks.yml đặt on cho gần như toàn bộ sự kiện nhưng default_webhook bị bỏ trống nên hệ thống không gửi log sang Discord.
- Tối ưu kết nối MySQL và quyền miễn trừ (Mức độ: Thấp): kết nối MySQL đặt max_connections: 3 và useSSL=false tới 11.11.11.20:3306; nếu lượng người chơi vào giờ cao điểm lớn hoặc quét lịch sử nhiều, pool 3 kết nối có thể bị nghẽn. Ngoài ra exempt_groups và exempt_players đang rỗng, use_group_weights: false, nên cần đảm bảo các cấp quản trị có node litebans.exempt đầy đủ.
- Lỗi đọc metadata JAR và tệp cũ trong thư mục (Mức độ: Thông tin): LiteBans.jar (1,576,117 bytes) báo lỗi unpack requires a buffer of 32 bytes khi trích xuất jar_descriptor tự động do cấu trúc đóng gói đặc thù của plugin, phiên bản thực tế 2.17.2 được xác nhận qua header các file cấu hình. Trong thư mục plugins/LiteBans còn có tệp sao lưu .pre-db-20261020-075112 và tệp .db cũ nên kiểm tra dọn dẹp nếu đã chuyển hẳn sang MySQL.
