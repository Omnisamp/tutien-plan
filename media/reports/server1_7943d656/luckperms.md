# Kênh Báo Cáo Plugin: LuckPerms (server1_7943d656)

- **Mã kênh (Unit ID)**: `luckperms`
- **Loại**: `plugin_dir_and_jar` | **JAR**: `LuckPerms-Bukkit-5.5.17.jar`
- **Nhóm chức năng**: Phân quyền, nhóm rank, danh hiệu và quản trị quyền hạn (Permissions & Rank Management)
- **Trạng thái**: Hoạt động ổn định với cấu hình gần như mặc định (H2 local), đóng vai trò loại cốt lõi được hơn 10 plugin gameplay và giao diện khác tích hợp sâu.

## 1. Vai Trò & Tóm Tắt
LuckPerms đóng vai trò hạ tầng phân quyền trung tâm cho server Tu Tiên server1_7943d656, quản lý nhóm người chơi, danh hiệu chat/tablist, quyền lợi gói nạp và cờ trạng thái sự kiện thông qua cơ sở dữ liệu H2 cục bộ.

## 2. Dùng Cho Việc Gì Trong Gameplay
LuckPerms là nền tảng quản lý quyền hạn, cấp bậc (VIP/Rank), danh hiệu (prefix/suffix) và cờ trạng thái cho toàn bộ server Tu Tiên. Trong gameplay, plugin không chỉ chia cấp quyền lệnh mà còn được dùng làm hệ thống lưu cờ nhận thưởng một lần (nạp lần đầu, 6 gói bundle, các mốc nạp tích lũy), kích hoạt gói Tu Luyện Offline x2 có thời hạn 30 ngày (giá 75 Tiên Ngọc trong menu shopdonate_rolls.yml), mở khóa tính năng tạo custom rank (yêu cầu rank5 lên rank6 trong LeDatCosmetics), phân quyền gói hội viên (VIP/MVP/Elite/Membership trong LeDatSignLink), hiển thị danh hiệu trên khung chat, Tablist, bảng tên nhân vật và bảo vệ tài khoản quản trị (owner, admin, staff).

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Phiên bản & kiến trúc: LuckPerms-Bukkit-5.5.17.jar (1.486.654 bytes), chạy chế độ độc lập server: global, tắt tra cứu Mojang/UUID cache ngoài (use-server-uuid-cache: false).
- Lưu trữ dữ liệu: storage-method: h2 (dữ liệu người dùng, nhóm, track, UUID và log lưu trong 2 file .db H2 cục bộ, tắt split-storage). Không kết nối MySQL/MariaDB/PostgreSQL/MongoDB từ xa.
- Đồng bộ & tin nhắn liên server: messaging-service: auto, auto-push-updates: true, push-log-entries: true, broadcast-received-log-entries: true, watch-files: true, sync-minutes: -1. Các dịch vụ Redis, NATS, RabbitMQ đều đang tắt (enabled: false).
- Tính toán quyền & kế thừa: primary-group-calculation: parents-by-weight, inheritance-traversal-algorithm: depth-first-pre-order, post-traversal-inheritance-sort: false, context-satisfy-mode: at-least-one-value-per-key. Bật toàn bộ cờ kế thừa toàn cục (include-global, include-global-world, apply-global-groups, apply-global-world-groups) và wildcard/regex/shorthand/Bukkit defaults/attachments.
- Xếp chồng Prefix/Suffix: meta-formatting.prefix và suffix đều chọn mục có trọng số cao nhất (format: highest), xử lý trùng lặp first-only, dấu cách ngăn middle-spacer là khoảng trắng.
- Cấu hình OP & bảo mật lệnh: enable-ops: true, auto-op: false, commands-allow-op: true, debug-logins: false, disable-bulkupdate: false, skip-bulkupdate-confirmation: false, prevent-primary-group-removal: false.
- Tích hợp Vault: vault-unsafe-lookups: false (chặn tra cứu người chơi offline trên main thread), vault-group-use-displaynames: true, vault-npc-group: default, vault-npc-op-status: false, vault-include-global: true, vault-ignore-world: false.
- Ngữ cảnh & bản dịch: contexts.json để trống (static-contexts và default-contexts đều rỗng), editor-keystore.json lưu 1 khóa công khai tin cậy cho Web Editor, auto-install-translations: true với 34 gói ngôn ngữ trong translations/repository/ (có vi_VN.properties).

## 4. Lệnh & Quyền Chính
- Lệnh quản trị LuckPerms hoạt động đầy đủ cho cả người chơi và console (commands-read-only-mode: false, disable-luckperms-commands: false, register-command-list-data: true, update-client-command-list: true). Các lệnh đang được plugin khác gọi tự động gồm: lp user <player> permission set <node> true, lp user <player> permission settemp <node> true 30d, lp user <player> permission unset <node>, lp user <player> parent add <group>, lp user <player> parent remove <group>, lp user <player> meta setprefix 999 <prefix>.
- Quyền hệ thống trong config.yml: luckperms.autoop (hiện bị vô hiệu vì auto-op: false); commands-allow-op: true (người có OP mặc định dùng được mọi lệnh /lp); argument-based-command-permissions: false; require-sender-group-membership-to-modify: false.
- Các nhóm (group) được tham chiếu từ cấu hình liên kết: default, vip1 đến vip10 (LeDatHideName), rank5, rank6 (LeDatCosmetics), membershiptop1 (LeDatSignLink), minhchuvolam (MMOPower), owner, admin, staff (LeDatNetwork-Backend).
- Các permission node được cấp và kiểm tra qua LuckPerms trong hệ thống: tutien.bundle.b1 đến tutien.bundle.b6, tutien.naplandau.claimed, mocnap.tutien.danhan.<id>, tutiencore.tuluyen.offline.x2, mmopower.top.1 đến mmopower.top.3, essentials.back, cosmetic.custommessage.*, ledathide.rank.vip1 đến ledathide.rank.vip10.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương gacha, tỷ lệ rơi, quái vật hay thế giới riêng do LuckPerms trực tiếp tạo ra. Plugin này tác động đến gameplay thông qua các menu của zMenu và tính năng liên kết sau:
- Menu BUNDLE.yml (zMenu): cấp và kiểm tra cờ quyền đã mua cho 6 gói bundle (tutien.bundle.b1 đến tutien.bundle.b6).
- Menu NAPLANDAU.yml (zMenu): cấp và kiểm tra cờ quyền đã nhận quà Nạp Lần Đầu (tutien.naplandau.claimed).
- Menu mocnap_premium_designer_detail_50tr.yml và pattern mocnap-claim.yml (zMenu): đánh dấu đã nhận mốc nạp (mocnap.tutien.danhan.<id>); riêng mốc 50.000.000đ gọi lệnh lp user %player_name% meta setprefix 999 để gán danh hiệu Tiên Đế Chí Tôn.
- Menu shopdonate_rolls.yml (zMenu): bán vật phẩm menu đồng hồ (CLOCK) tên Tu Luyện Offline x2 (30 Ngày) giá 75 Tiên Ngọc, chạy lệnh settemp 30 ngày cho quyền tutiencore.tuluyen.offline.x2 và hiển thị thời gian còn lại bằng %luckperms_expiry_time_tutiencore.tuluyen.offline.x2%.
- Hệ thống Fake Rank trong LeDatHideName (nick-ranks): hỗ trợ chọn giả danh các bậc default và vip1 đến vip10 với prefix màu tương ứng.
- Hệ thống Custom Rank trong LeDatCosmetics (custom-rank.yml): cho phép nhóm rank5 tạo prefix riêng (3 đến 12 ký tự, giá thuê 200 xu/30 ngày hoặc 900 xu vĩnh viễn, đổi tên 50 xu) và chuyển sang nhóm rank6 với priority prefix 200.

## 6. Liên Kết Hệ Sinh Thái Plugin
- zMenu (cửa hàng nạp, mốc nạp, bundle): dùng lệnh console lp user và PlaceholderAPI (%luckperms_has_permission_..., %luckperms_expiry_time_...) để đánh dấu nhận quà một lần và bán buff tu luyện có thời hạn.
- TAB, LPC, UnlimitedNameTags: lấy prefix/suffix từ LuckPerms (%luckperms-prefix%, %luckperms-suffix%, {prefix}, {suffix}, %luckperms_prefix%) để hiển thị cảnh giới, rank và danh hiệu trên chat, tablist và nametag.
- LeDatCosmetics: kiểm tra nhóm rank5 trước khi cho tạo custom rank, nâng lên nhóm rank6 và ghi node prefix với priority 200; nhóm rank6 được bypass quyền cosmetic.custommessage.*.
- LeDatHideName: tự động quét các nhóm LuckPerms không phải staff (loại trừ staff*, admin*, owner*, mod*, helper*, dev*, v.v.) và ánh xạ fake rank cho default và vip1 đến vip10.
- LeDatSignLink: đồng bộ trạng thái membership từ MySQL khi người chơi vào server để tự động cấp/gỡ quyền essentials.back hoặc nhóm group.membershiptop1.
- LeDatNetwork-Backend: giám sát sự kiện LuckPerms (luckperms-events: true) và bảo vệ 3 nhóm đặc quyền owner, admin, staff trong cơ chế chống leo thang quyền admin.
- LeDatClone-Backend & LeDatFunnel: đọc prefix/suffix từ LuckPerms (prefer-luckperms-prefix/suffix: true) để đồng bộ hiển thị cho clone/hệ thống phân tích luồng người chơi.
- GrimAC: tận dụng hook sự kiện LuckPerms để cập nhật quyền bypass anticheat theo thời gian thực (update-permission-ticks: -1).
- MMOPower (đang tắt enabled: false): cấu hình sẵn lệnh lp user cấp/thu hồi quyền mmopower.top.1..3 và nhóm minhchuvolam theo bảng xếp hạng lực chiến (lucchien).
- ajLeaderboards: tùy chọn register-lp-contexts đang tắt (false).

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Thiếu dữ liệu DB thực tế trong snapshot: 2 file .db của H2 bị bỏ qua khi trích xuất (non_text_.db: 2), do đó không thể kiểm tra trực tiếp danh sách permission node chi tiết của từng nhóm trong database mà phải xác minh gián tiếp qua các plugin liên kết.
- Rủi ro dùng H2 cục bộ trong mô hình cụm nhiều server: storage-method đang là h2, server là global và Redis/NATS/RabbitMQ đều tắt. Nếu cụm có nhiều server backend dùng chung rank/quyền hoặc cho người chơi chuyển kênh, dữ liệu LuckPerms sẽ không tự động đồng bộ giữa các server.
- Rủi ro khi dùng permission node làm cờ nhận thưởng một lần (zMenu): việc kiểm tra %luckperms_has_permission_mocnap.tutien.danhan.*%, tutien.bundle.b1..b6 và tutien.naplandau.claimed sẽ trả về true nếu tài khoản có quyền wildcard (*) hoặc quyền kế thừa cao, khiến admin/staff hoặc người bị gán nhầm wildcard bị chặn nhận quà. Nên cân nhắc chuyển cờ trạng thái nhận quà sang database của plugin chuyên biệt thay vì lưu trong cây quyền.
- Xung đột gia hạn quyền tạm thời: temporary-add-behaviour đang đặt là deny. Khi mua Tu Luyện Offline x2 (30 Ngày), hiện tại menu ẩn nút mua nếu đã có quyền, nhưng nếu sau này mở cho phép cộng dồn hoặc tặng quà gia hạn khi vẫn còn hạn 30 ngày thì lệnh settemp sẽ bị từ chối nếu không đổi sang accumulate hoặc thêm cờ --accumulate.
- Bảo mật OP và quyền quản trị /lp: enable-ops: true và commands-allow-op: true cho phép bất kỳ tài khoản OP nào chạy toàn bộ lệnh LuckPerms (kể cả set quyền và bulkupdate). Dù LeDatNetwork-Backend có lớp bảo vệ riêng, nên tắt commands-allow-op: false và kiểm soát chặt chẽ quyền admin để giảm bề mặt tấn công.
- Độ ưu tiên prefix của Mốc Nạp 50tr: lệnh meta setprefix 999 trên từng user sẽ luôn đè lên custom rank prefix (priority 200 trong LeDatCosmetics) vì meta-formatting.prefix đang chọn highest. Cần thống nhất cho người chơi biết hoặc cho phép ẩn/chuyển đổi nếu họ muốn giữ custom rank đã thuê.
- Lỗi đọc metadata file JAR trong công cụ audit: jar_descriptor báo lỗi unpack requires a buffer of 32 bytes đối với LuckPerms-Bukkit-5.5.17.jar (dung lượng 1.486.654 bytes), cần đối chiếu mã băm SHA-256 với bản phát hành chính thức của LuckPerms để đảm bảo file JAR không bị hỏng hoặc chỉnh sửa ngoài luồng.
