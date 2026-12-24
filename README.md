# Cho con dùng máy tính an toàn — hướng dẫn cho cha mẹ

Cách một gia đình dựng "góc học an toàn" cho trẻ lớp 1–2 trên PC Linux (Zorin OS / Ubuntu):
**trình duyệt chỉ mở được những trang cha mẹ cho phép**, mở máy ra là thấy trang chủ riêng của con,
và cha mẹ chỉnh danh sách từ **một chỗ duy nhất** (không phải đi sửa từng máy).

> Đây là kinh nghiệm thực tế của một phụ huynh, không phải sản phẩm thương mại. Hãy đọc kỹ mục
> **"Giới hạn"** ở cuối trước khi tin vào nó. Mọi địa chỉ IP trong tài liệu (`192.168.1.10`...) chỉ là ví dụ — thay bằng của nhà bạn.

## Ảnh demo
Xem thư mục [`demo/`](demo/) (mở `demo/index.html`): trang chủ trên máy con, trang bị chặn, Góc học, và các trang quản lý dành cho cha mẹ. Dữ liệu trong ảnh là giả.

---

## 1. Ý tưởng: "danh sách trắng" thay vì "danh sách đen"

Chặn từng trang xấu là không bao giờ hết. Ngược lại: **chặn tất cả, chỉ mở vài trang cần thiết** (trang bài tập của trường, vài kênh YouTube đã xem kỹ, trang học tự làm).
Trình duyệt Chrome / Brave / Edge có sẵn tính năng này qua *chính sách doanh nghiệp* (managed policy):

```json
{
  "URLBlocklist": ["*"],
  "URLAllowlist": ["lms360.vn", "youtube-nocookie.com/embed"],
  "IncognitoModeAvailability": 1,
  "DeveloperToolsAvailability": 2
}
```

- `URLBlocklist: ["*"]` chặn mọi địa chỉ; `URLAllowlist` mở ngoại lệ.
- `IncognitoModeAvailability: 1` tắt chế độ ẩn danh; `DeveloperToolsAvailability: 2` tắt công cụ nhà phát triển (con khỏi "nghịch" trang).
- File đặt ở: Brave `/etc/brave/policies/managed/`, Chrome `/etc/opt/chrome/policies/managed/` (cần quyền root nên **con không tự sửa được** nếu tài khoản của con không có sudo).

Kiểm tra: mở `brave://policy` (hoặc `chrome://policy`) → thấy các dòng trên là thành công.

## 2. Sơ đồ cả hệ thống

```
        Cha mẹ sửa danh sách tại đây (1 chỗ)
                      │
        ┌─────────────▼──────────────┐
        │  Máy chủ nhỏ trong nhà     │  mini PC / Raspberry Pi / TV box cũ
        │  - allowlist.json          │  phục vụ 2 file tĩnh qua HTTP
        │  - trangchu.html           │
        └───────┬─────────────┬──────┘
   mỗi phút kéo │             │ mỗi phút kéo
        ┌───────▼───┐   ┌─────▼─────┐
        │ PC của bé 1│   │ PC của bé 2│   kid-policy-sync (systemd timer, root)
        │ trình duyệt│   │ trình duyệt│   → ghi chính sách → trình duyệt tự nhận
        └────────────┘   └────────────┘
```

Lợi ích: thêm/bớt một trang → sửa 1 file trên máy chủ → trong ~1 phút mọi máy của con đều nhận. Máy chủ tắt thì máy con **giữ nguyên danh sách cũ** (vẫn an toàn).

Nếu nhà bạn chỉ có **1 máy**, bỏ qua máy chủ: chép thẳng file chính sách ở mục 1 vào thư mục `managed/` (mục 4).

---

## 3. Chuẩn bị (làm một lần)

1. **Tài khoản riêng cho con**, *không có quyền sudo/admin*. Cha mẹ giữ tài khoản admin với mật khẩu mạnh, con không biết.
   (Nếu để con có sudo thì con có thể gỡ chính sách — toàn bộ hệ thống vô nghĩa.)
2. **Chỉ để một trình duyệt** (đã có chính sách). Gỡ Firefox/Chromium/Edge nếu có, hoặc áp chính sách tương tự cho chúng.
3. **Cố định IP** của máy chủ trong router (DHCP reservation theo MAC) để địa chỉ không đổi.
4. Quyết định danh sách trang: bắt đầu **ít thôi** (trang trường, 1–2 kênh học). Thiếu gì thêm sau, 1 phút là xong.

## 4. Cách A — một máy, làm tay (10 phút)

Trên máy của con, dùng tài khoản admin:

```bash
sudo mkdir -p /etc/brave/policies/managed          # Chrome: /etc/opt/chrome/policies/managed
sudo nano /etc/brave/policies/managed/kid.json     # dán JSON ở mục 1, sửa danh sách trang
```

Đóng hẳn trình duyệt, mở lại, vào `brave://policy` kiểm tra. Mở thử một trang ngoài danh sách → phải bị chặn.

## 5. Cách B — máy chủ + tự đồng bộ (nhiều máy)

### 5.1 Máy chủ
```bash
sudo mkdir -p /srv/kid
sudo cp examples/allowlist.json examples/trangchu.html /srv/kid/
sudo cp examples/kid-server.service /etc/systemd/system/
sudo systemctl enable --now kid-server
curl http://127.0.0.1:8090/allowlist.json        # phải thấy nội dung
```
Sửa `192.168.1.10` trong `allowlist.json` và `trangchu.html` thành IP máy chủ của bạn.

`allowlist.json` (ví dụ):
```json
{
  "urls": ["192.168.1.10:8090", "lms360.vn", "youtube-nocookie.com/embed", "youtube.com/embed"],
  "home": "http://192.168.1.10:8090/trangchu.html"
}
```

### 5.2 Mỗi máy của con (admin gõ mật khẩu sudo tại chỗ)
```bash
sudo install -m 755 examples/kid-policy-sync /usr/local/sbin/kid-policy-sync
sudo nano /usr/local/sbin/kid-policy-sync        # sửa SERVER=... cho đúng IP máy chủ
sudo cp examples/kid-policy-sync.service examples/kid-policy-sync.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now kid-policy-sync.timer
sudo systemctl start kid-policy-sync.service       # chạy thử ngay
cat /etc/brave/policies/managed/kid-allowlist.json  # phải thấy chính sách
```

Script chỉ chấp nhận mục đúng dạng `ten-mien[:cong][/duong-dan]`, tự thêm "chặn tất cả", tắt ẩn danh/DevTools/chế độ khách, và **không ghi đè khi không lấy được danh sách**.

### 5.3 Thêm/bớt trang từ nay về sau
Sửa `/srv/kid/allowlist.json` trên máy chủ → chờ ≤ 1 phút → đóng/mở lại trình duyệt của con.

## 6. Trang chủ riêng cho con
`examples/trangchu.html` là một trang HTML tĩnh có vài nút to (bài tập, trang học...). Đặt làm trang chủ + trang mở khi khởi động (script đã làm việc đó qua `HomepageLocation`, `RestoreOnStartupURLs`).
Muốn đẹp/hay hơn: tự làm "góc học" (bài tập Toán, Tiếng Việt, Tiếng Anh tự chấm, có đọc to) — đây cũng chỉ là trang web tĩnh, thêm địa chỉ vào danh sách là xong. Có thể nhờ Claude Code/ChatGPT viết giúp.

## 7. YouTube: cẩn thận nhất
- Mở **cả youtube.com** nghĩa là mở cả đề xuất video, bình luận, "Shorts" — rất khó kiểm soát. Tránh.
- Cách ổn hơn: chỉ cho phép `youtube.com/embed` và `youtube-nocookie.com/embed`, rồi **tự làm trang của nhà** nhúng sẵn các video/danh sách phát đã duyệt. Chính sách chặn *điều hướng trang*, không chặn ảnh/video nhúng, nên video nhúng vẫn chạy.
- Lưu ý: ký tự `@` trong bộ lọc URL của Chromium bị hiểu là dấu bắt đầu tham số, nên mục kiểu `youtube.com/@ten-kenh` **không có tác dụng**.
- **Đừng tin tiêu đề/ảnh bìa.** Có kênh tiêu đề "sạch" nhưng nội dung chèn cảnh bạo lực hoặc "brainrot". Cha mẹ nên tự xem trước, ưu tiên kênh nhà trường/đài truyền hình/kênh giáo dục lâu năm.

## 8. Lớp bảo vệ thứ hai: lọc DNS (tuỳ chọn)
[AdGuard Home](https://github.com/AdguardTeam/AdGuardHome) cài trên máy chủ, trỏ DNS của PC con (hoặc cả router) về đó, bật bộ lọc người lớn/độc hại + "Safe Search". Có tác dụng cả với ứng dụng không phải trình duyệt. Nó là *lớp phụ*, không thay cho danh sách trắng.

## 9. Điều khiển từ xa (tuỳ chọn)
Cài `openssh-server` trên máy của con, tạo khóa SSH từ máy cha mẹ, rồi có thể khóa màn hình từ xa: `loginctl lock-sessions` (hết giờ học thì khóa). Không dùng mật khẩu qua SSH; chỉ khóa công khai.

---

## 10. Dùng Claude Code (hoặc AI tương tự) để làm giúp — quy tắc an toàn
Nếu nhờ AI cài đặt, hãy dán kèm các quy tắc này:

- **Không bao giờ tự nhập hoặc lưu mật khẩu.** Lệnh cần `sudo` → dừng lại, để cha mẹ tự gõ.
- Sao lưu (`.bak`) trước mọi lần sửa file — nhưng **đừng để file phụ trong thư mục `managed/`** (Brave đọc mọi file trong đó, bản cũ có thể thắng bản mới và gây "Conflict"). Để bản sao ở nơi khác.
- Không xóa gì, không đổi quyền tài khoản nếu chưa hỏi.
- Mỗi bước xong báo kết quả và chờ cha mẹ xác nhận.
- Trong cấu hình chỉ dùng IP/ví dụ giả khi chia sẻ công khai; **không đăng IP, tên tài khoản, khóa SSH, mật khẩu lên mạng**.

## 11. Giới hạn — hãy trung thực với chính mình
- Đây là **rào chắn cho trẻ nhỏ**, không phải tường thành. Trẻ lớn hơn, giỏi hơn vẫn có thể vượt: khởi động từ USB, cài trình duyệt khác vào thư mục cá nhân (ví dụ Flatpak chế độ người dùng), dùng điện thoại/máy khác của bạn bè.
- Mạnh hơn: tài khoản con **không có sudo**, mật khẩu BIOS + tắt boot USB, và (nếu cần) ép DNS ở router chặn DNS lạ.
- Công nghệ không thay được việc **ngồi cạnh, trò chuyện, đặt giờ**. Hãy nói với con vì sao có quy tắc, và dặn: "gặp gì lạ/sợ thì gọi bố mẹ, con không bị mắng".
- Danh sách trắng quá chặt sẽ làm con bực vì trang học không mở được → hãy thêm nhanh khi cần (đó là lý do cần đồng bộ 1 chỗ).
- Phần mềm/cú pháp chính sách có thể đổi theo phiên bản trình duyệt; luôn kiểm tra bằng `brave://policy` / `chrome://policy`.

## 12. Các lỗi hay gặp
| Hiện tượng | Nguyên nhân / cách xử |
|---|---|
| Sửa danh sách mà trình duyệt không đổi | Chưa đóng hẳn trình duyệt; chờ 1 phút; xem `brave://policy` có dòng "Conflict" không |
| Trang `youtube.com/@kenh` vẫn bị chặn | `@` không dùng được trong bộ lọc; dùng trang nhúng của nhà |
| Mục có đường dẫn với IP (`192.168.1.10/abc`) không ăn | Dùng dạng `IP:cổng` cho cả máy chủ |
| Máy con không lấy được danh sách | Máy chủ tắt/IP đổi; chính sách cũ vẫn giữ. Kiểm `journalctl -u kid-policy-sync` |
| Link của trường báo lỗi | Kiểm tra đúng tên miền (ví dụ trang bài tập có thể là `.vn` chứ không phải `.edu.vn`) |

---
Các file mẫu trong thư mục `examples/`. Tự do sao chép, chỉnh cho gia đình mình. Chúc các bé học vui và an toàn!
