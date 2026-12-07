# Hướng dẫn đóng gói thành APK bằng PWABuilder

App gồm các file: `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`.
Tất cả phải nằm **cùng một thư mục**.

## 1. Đưa app lên một địa chỉ HTTPS (miễn phí)
PWABuilder cần một đường link HTTPS, không đọc được file nằm trên máy.
- **GitHub Pages**: tạo repo, tải 6 file lên, vào Settings > Pages > chọn nhánh `main`, thư mục `/ (root)`.
- **Netlify**: vào app.netlify.com/drop, kéo cả thư mục vào là có link.
Link sẽ có dạng `https://ten-ban.github.io/ten-repo/` hoặc `https://ten.netlify.app/`.

## 2. Kiểm tra offline
Mở link bằng Chrome, chờ trang tải xong, mở Thiết lập trong app: dòng "Chế độ offline" phải báo sẵn sàng.
Sau đó bật chế độ máy bay và tải lại trang: app vẫn phải chạy.
Lần mở đầu tiên cần có mạng để tải font chữ. Từ lần sau font được lưu lại.

## 3. Tạo APK
1. Vào https://www.pwabuilder.com và dán link HTTPS ở bước 1.
2. Bấm Start. PWABuilder kiểm tra manifest và service worker, cả hai đều phải đạt.
3. Bấm Package for stores, chọn Android.
4. Điền Package ID (ví dụ `com.tenban.chinhsuaanh`), tên app, phiên bản. Giữ chế độ Signing key: New nếu chưa có khoá.
5. Bấm Generate và tải file zip về. Trong zip có file `.apk` (cài thử) và `.aab` (đưa lên Google Play), cùng file khoá ký.
6. **Giữ cẩn thận file khoá ký và mật khẩu**, mất là không cập nhật được app trên Google Play.

## 4. Cài thử
Chép file `.apk` sang điện thoại Android và mở để cài (cho phép cài từ nguồn không xác định).

## Lưu ý
- Nếu sửa app và đưa lên lại, hãy đổi `const C='tcmg-v1'` trong `sw.js` thành `tcmg-v2` để máy người dùng tải bản mới.
- Nhập giọng nói phụ thuộc dịch vụ nhận dạng của trình duyệt nên có thể không dùng được khi mất mạng.
- Khi chạy từ file HTML riêng hoặc APK, nút lưu tải file thẳng về máy, file dự án có đuôi `.tcmg`.

## Đóng gói cho Windows và lỗi "Couldn't find a suitable base image"
- Lỗi này nghĩa là PWABuilder không đọc được icon vuông PNG từ 512x512 trở lên trong manifest.
- Dùng bộ icon mới trong gói này (có đủ 48 đến 1024 px, kèm bản 1024 và bản maskable). Hãy **tải lên lại TẤT CẢ file icon-*.png và manifest.json** lên hosting, ghi đè bản cũ.
- Icon phải là file PNG nguyên bản. Đừng tải về rồi lưu lại bằng ứng dụng khác, vì một số công cụ gắn thêm dữ liệu ẩn vào file PNG làm PWABuilder không đọc được.
- Kiểm tra: mở `https://<link-của-bạn>/icon-512.png` trên trình duyệt, ảnh phải hiện ra và rộng 512 px. Mở `https://<link-của-bạn>/manifest.json` để xem danh sách icon.
- GitHub Pages cần khoảng 1 đến 2 phút để cập nhật. Sau đó nhập lại link trên PWABuilder (có thể thêm `?v=2` sau link) để nó đọc lại manifest.
