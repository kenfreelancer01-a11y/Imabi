# Imabi Study Hub

Web app đọc và quản lý bài ngữ pháp Imabi. Toàn bộ bài (và bản dịch tiếng Việt) nằm trong các file `data-*.json` (gói này không có thư mục con).

## Đăng lên GitHub Pages
1. Tạo repository mới trên GitHub (ví dụ `imabi-study-hub`).
2. Giải nén gói này, rồi tải **toàn bộ file** lên (kéo thả tất cả cùng lúc) repository (nút *Add file → Upload files*). Nhớ giữ cả file `.nojekyll`.
3. Vào *Settings → Pages*, chọn *Deploy from a branch*, nhánh `main`, thư mục `/ (root)`, rồi Save.
4. Sau 1–2 phút, mở `https://<tên-github>.github.io/<tên-repo>/`.
5. Trên điện thoại, mở link và chọn *Thêm vào màn hình chính* để cài như app.

## Cập nhật dữ liệu
Xuất gói mới từ artifact và ghi đè các file lên repository. Lần mở tiếp theo app sẽ nạp lại bài và bản dịch.
Nhóm bài bạn đã sắp xếp trên thiết bị chỉ được nạp từ gói khi thiết bị chưa có nhóm nào.

Dữ liệu chỉ lưu trong trình duyệt của người đọc, không gửi đi đâu.
