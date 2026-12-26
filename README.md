# Thiệp Cưới Online — Hà Văn Nhật & Nguyễn Thu Trang

Thiệp cưới online tĩnh (HTML/CSS/JS thuần, không cần build tool) gồm:

- Trang bìa mở thiệp (chạm để mở, tự bật nhạc nền)
- Thiệp mời Lễ Thành Hôn (giờ / ngày / địa chỉ nhà trai)
- Thông tin cô dâu / chú rể
- Đếm ngược ngày cưới
- Lịch trình hôn lễ (Lễ Nạp Tài, Bữa cơm thân mật, Lễ Thành Hôn)
- Album ảnh cưới
- Bản đồ chỉ đường nhà trai và nhà gái (nhúng Google Maps)
- Mã QR mừng cưới (chú rể + cô dâu)
- Sổ lời chúc dùng chung cho mọi khách, realtime (Firebase Firestore) — kèm hiệu ứng lời chúc bay lên
- Responsive cho điện thoại

## Cấu trúc thư mục

```
thiepcuoinhattrang/
├── index.html
├── README.md
└── assets/
    ├── css/style.css
    ├── js/script.js
    ├── js/firebase-config.js  (config Firebase project)
    ├── audio/  (nhạc nền)
    └── img/    (ảnh cưới, ảnh QR)
```

Nhạc nền: *Ta Là Của Nhau* (file `assets/audio/ta-la-cua-nhau.mp3`, do bạn tự
cung cấp). Lưu ý đây là bài hát có bản quyền — chỉ nên dùng cho thiệp cá nhân
chia sẻ riêng cho khách mời, cân nhắc trước khi đăng công khai rộng rãi hoặc
quảng bá trang. Nếu muốn đổi bài khác, thay file trong `assets/audio/` (giữ
tên `ta-la-cua-nhau.mp3` hoặc sửa lại `src` của thẻ `<audio>` trong
`index.html`).

### Sổ lời chúc (Firebase Firestore)

Lời chúc được lưu trong Firestore (project `thiep-cuoi-nhat-trang`), collection
`wishes` — mọi khách xem cùng một danh sách, cập nhật realtime, không cần tải
lại trang. Config kết nối nằm ở `assets/js/firebase-config.js`.

Rules Firestore đang áp dụng (ai cũng gửi/xem được, nhưng không sửa/xoá được
lời chúc của người khác):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /wishes/{wishId} {
      allow read: if true;
      allow create: if request.resource.data.name is string
                    && request.resource.data.name.size() > 0
                    && request.resource.data.name.size() < 60
                    && request.resource.data.message is string
                    && request.resource.data.message.size() > 0
                    && request.resource.data.message.size() < 300;
      allow update, delete: if false;
    }
  }
}
```

Nếu muốn đổi sang project Firebase khác, thay giá trị trong
`assets/js/firebase-config.js` rồi tạo collection `wishes` + rules ở trên trên
project mới.

> `apiKey` trong `firebase-config.js` không phải bí mật cần giấu — Firebase xác
> định quyền truy cập bằng Firestore Rules (ở trên), không phải bằng việc giấu
> apiKey. Để trong repo công khai trên GitHub là bình thường.

## Chạy thử ở máy local

Chỉ cần mở trực tiếp file `index.html` bằng trình duyệt, hoặc chạy một server tĩnh đơn giản:

```bash
# Python
python -m http.server 8000

# hoặc Node
npx serve .
```

Sau đó truy cập http://localhost:8000

## Deploy lên GitHub Pages

1. Tạo repository mới trên GitHub (ví dụ `thiep-cuoi-nhat-trang`).
2. Khởi tạo git và đẩy code lên (nếu chưa làm):

   ```bash
   git init
   git add .
   git commit -m "Thiệp cưới online Nhật & Trang"
   git branch -M main
   git remote add origin https://github.com/<username>/<repo>.git
   git push -u origin main
   ```

3. Vào repo trên GitHub → **Settings → Pages**.
4. Ở mục **Build and deployment**, chọn **Source: Deploy from a branch**.
5. Chọn **Branch: main**, thư mục **/ (root)** → **Save**.
6. Sau 1–2 phút, trang sẽ có tại:
   `https://<username>.github.io/<repo>/`

## Tuỳ chỉnh nội dung

- Đổi ảnh: thay file trong `assets/img/` (giữ nguyên tên hoặc sửa lại đường dẫn `src` trong `index.html`).
- Đổi ngày giờ đếm ngược: sửa biến `WEDDING_DATE` trong `assets/js/script.js`.
- Đổi thông tin ngân hàng/QR: sửa phần `<section class="gift-section">` trong `index.html`.
- Đổi địa chỉ bản đồ: sửa `src` của các thẻ `<iframe>` và link "Mở Google Maps" trong `index.html`.
- Đổi nhạc nền: thay file `assets/audio/cuoi-thoi.mp3` (giữ nguyên tên hoặc sửa `src` của thẻ `<audio>`).

## Link mời riêng cho từng khách

Mở `tao-link.html` (ví dụ `https://<tên-miền>/tao-link.html`), chọn cách xưng hô
(Bạn / Anh / Chị...), nhập tên khách (mỗi dòng một người) rồi bấm **Tạo link**.
Mỗi khách có một link dạng `index.html?to=Bạn%20Minh`; khi mở, trang bìa sẽ hiện
"Trân trọng kính mời — Bạn Minh — đến dự lễ cưới của Nhất & Trang".
Link không có `?to=` vẫn hiện trang bìa như cũ.
