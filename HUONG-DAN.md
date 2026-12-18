# Website theo dõi tiến độ công việc — Hướng dẫn

## Nâng cấp lên v4 (từ v3)
1. Apps Script: dán `Code.gs` mới → Lưu → chạy **setup** (tự thêm cột *Chỉ đạo / Giao việc* và *Hỗ trợ*, đổi *Phối hợp* → *Bộ phận*, chuyển dữ liệu cột cũ *Chỉ đạo / Hỗ trợ* sang 2 cột mới — tên có “BOD” vào Chỉ đạo, còn lại vào Hỗ trợ. Cột cũ đổi tên thành “(cũ)”, có thể xóa sau khi kiểm tra).
2. **Triển khai → Quản lý các bản triển khai → ✏️ → Phiên bản mới**.
3. GitHub: thay `index.html`.

## Nâng cấp lên v3 (đã có website đang chạy)
1. Apps Script: xóa code cũ → dán `Code.gs` mới → Lưu → chọn hàm **setup** → **Chạy** → cấp quyền (lần này Google hỏi thêm quyền *kết nối dịch vụ bên ngoài* để gọi Gemini — bấm Cho phép).
   `setup` tự thêm các cột mới vào Google Sheet: *Tiêu đề (KO)… Ngày kết thúc, Link dự án* (Công việc), *Nội dung (KO), Đến ngày, Giờ kết thúc* (Kế hoạch). Không cần sửa Sheet bằng tay.
2. **Triển khai → Quản lý các bản triển khai → ✏️ → Phiên bản: Phiên bản mới → Triển khai** (giữ nguyên link cũ).
3. GitHub: thay `index.html` bằng file mới (Add file → Upload files → Commit).
4. Đăng nhập website → ⚙ Cài đặt → **Dịch tất cả mục còn thiếu tiếng Hàn** (dịch các việc cũ chưa có bản tiếng Hàn).



Gói gồm 3 phần, làm theo đúng quy trình bạn đã dùng cho Coway E-Learning (GitHub Pages + Google Apps Script):

| File | Dùng để |
|---|---|
| `index.html` | Toàn bộ website (1 file). Đưa lên GitHub Pages. |
| `Code.gs` | Máy chủ: đọc/ghi Google Sheet, lưu ảnh & file lên Google Drive. |
| `Theo_doi_tien_do_cong_viec_toi_uu.xlsx` | Dữ liệu đã chuẩn hóa — mở bằng Google Sheets làm cơ sở dữ liệu. |

Sếp chỉ cần mở link website, **không cần tài khoản**. Chỉ bạn (admin, có mật khẩu) mới sửa được.

---

## Bước 1 — Tạo Google Sheet (5 phút)
1. Tải `Theo_doi_tien_do_cong_viec_toi_uu.xlsx` lên Google Drive → chuột phải → **Mở bằng Google Trang tính** → **Tệp → Lưu dưới dạng Google Trang tính**.
2. Giữ nguyên tên các sheet: **Công việc · Lịch làm việc · Kế hoạch · Hồ sơ** và dòng tiêu đề (dòng 1).

## Bước 2 — Gắn Apps Script
1. Trong Google Sheet: **Tiện ích mở rộng → Apps Script**.
2. Xóa code mẫu, dán toàn bộ `Code.gs` → Lưu.
3. Chọn hàm **setup** → **Chạy** → cấp quyền (Google sẽ hỏi quyền Sheet + Drive). Hàm này tạo thư mục Drive *“Website tiến độ - Ảnh & File”*.
4. **Triển khai → Tùy chọn triển khai mới → Ứng dụng web**
   - Thực thi với tư cách: **Tôi**
   - Người có quyền truy cập: **Bất kỳ ai**
5. Sao chép **URL ứng dụng web** (dạng `https://script.google.com/macros/s/.../exec`).

> Nên dùng Gmail cá nhân (như dự án E-Learning). Tài khoản công ty có thể chặn chia sẻ “Bất kỳ ai” → sếp không xem được ảnh/file.

## Bước 3 — Đưa website lên GitHub Pages
1. Mở `index.html` bằng Notepad/VS Code, tìm dòng `API_URL: '',` (gần đầu phần script) → dán URL ở Bước 2 vào giữa hai dấu `'`.
2. Tạo repo mới trên GitHub (ví dụ `tien-do`) → **Add file → Upload files** → tải `index.html` lên.
3. **Settings → Pages → Branch: main / root → Save**. Sau ~1 phút có link `https://<tên>.github.io/tien-do/` → gửi link này cho sếp.

## Bước 4 — Đăng nhập & đổi mật khẩu
- Bấm **Quản trị** (biểu tượng ổ khóa) → mật khẩu ban đầu: `doimatkhau`.
- Vào **Cài đặt (⚙) → Mật khẩu** → đổi ngay.

---

## Dùng hằng ngày (chế độ Quản trị)
| Muốn | Làm |
|---|---|
| Thêm việc / ý tưởng | **+ Thêm việc** (thanh vàng trên cùng) |
| Cập nhật trạng thái nhanh | Mở việc → **Cập nhật nhanh** |
| Đánh dấu quan trọng | Bấm ⭐ trên thẻ → hiện ở mục **Nổi bật** trang Tổng quan |
| Ý tưởng được duyệt | Sửa việc → phần **Phê duyệt**: Đã duyệt, người duyệt, ngày, kết luận |
| Liên kết ý tưởng → triển khai | Ở việc triển khai, chọn **Thuộc ý tưởng / việc** → ý tưởng tự hiện tiến độ “x/y việc xong” |
| Ảnh | **Tải ảnh** (tự nén) hoặc **Dán link** Google Drive. Ảnh đầu = ảnh bìa; bấm “Ảnh bìa” để đổi, ✕ để xóa |
| Website đã làm | Phần **Website / Link** → hiện ở trang **Tài liệu → Website** |
| Link dự án (thư mục Drive, Notion, Trello…) | Phần **Link dự án** → trang **Tài liệu → Link dự án** |
| Việc kéo dài nhiều ngày | Chọn **Ngày kết thúc** (bấm Hoàn thành sẽ tự điền hôm nay) |
| Nghỉ phép / công tác nhiều ngày | Trang Lịch → bấm ngày đầu → chọn **Đến ngày** |
| Dải ảnh đầu trang | Tự lấy ảnh từ các công việc (mới nhất trước), tự chạy, có nút ‹ › |
| File báo cáo | **Tải file lên** hoặc dán link Drive / Docs / Sheets / Slides / PDF → sếp xem ngay trên web |
| Ngày công | Trang **Lịch** → bấm vào ngày → chọn Đi làm / OT / Công tác / Sự kiện / Đào tạo / Nghỉ |
| Lịch sắp tới | **Lịch → Kế hoạch → + Thêm kế hoạch**; tick ✓ khi xong |
| Nhắc việc | Đặt **Deadline** hoặc **Nhắc việc vào ngày** → chuông 🔔 báo khi quá hạn / sắp đến hạn |
| Gửi sếp 1 việc cụ thể | Mở việc → biểu tượng 🔗 → dán link |
| Báo cáo in / PDF | **Xuất báo cáo** → chọn “Lưu dưới dạng PDF” |
| Sửa nhiều dòng một lúc | Sửa thẳng trên Google Sheet → website tự cập nhật khi tải lại |

**Tự dịch tiếng Hàn:** khi lưu việc / kế hoạch / hồ sơ, Apps Script tự dịch sang tiếng Hàn. Mặc định dùng **Google Dịch** (miễn phí). Muốn dịch tự nhiên hơn: lấy API key Gemini miễn phí tại aistudio.google.com → *Get API key* → dán vào ⚙ Cài đặt → *Tự dịch tiếng Hàn* → Lưu key. Ô tiếng Hàn bạn tự sửa sẽ được giữ nguyên; sửa tiếng Việt thì bản tiếng Hàn được dịch lại. Sửa trực tiếp trên Google Sheet: menu **Website tiến độ → Dịch tiếng Hàn cho các ô còn trống**.

**Tiếng Hàn cho sếp:** nút **VI | 한국어** ở góc trên (menu trái trên máy tính, thanh trên cùng trên điện thoại). Gửi sếp link có đuôi `?lang=ko` (ví dụ `https://<tên>.github.io/tien-do/?lang=ko`) để mở thẳng bằng tiếng Hàn. Menu, biểu đồ, trạng thái tự dịch; nội dung từng việc lấy từ các cột **(KO)** trong Google Sheet hoặc mục *“한국어 · Bản tiếng Hàn”* khi thêm/sửa việc — để trống thì hiện tiếng Việt.

**Ngày công:** ngày thường (T2–T6) từ ngày onboarding tự tính là đi làm — lịch không hiện chữ “Đi làm” nữa. Chỉ đánh dấu ngày khác thường (OT, công tác, sự kiện, đào tạo, nghỉ); bấm lại vào nút đang chọn để bỏ chọn. Ô lịch ghi đủ tên công việc, màu theo **Mảng**. Đổi thành T2–T7 hoặc tắt trong **Cài đặt → Hồ sơ**.

## Chế độ demo
Khi `API_URL` để trống, website chạy demo: dữ liệu lưu trên trình duyệt đang dùng, mật khẩu `admin123`. Chỉ để xem thử — sếp mở máy khác sẽ không thấy thay đổi của bạn.

## Khi sửa Code.gs
Sau khi sửa: **Triển khai → Quản lý các bản triển khai → ✏️ → Phiên bản: Mới → Triển khai** (giữ nguyên URL).

## Lưu ý bảo mật
Ai có link đều xem được nội dung (không cần đăng nhập) — đúng yêu cầu để sếp xem nhanh. Không đưa thông tin mật lên website. Trang đã gắn `noindex` để Google không tìm thấy.
