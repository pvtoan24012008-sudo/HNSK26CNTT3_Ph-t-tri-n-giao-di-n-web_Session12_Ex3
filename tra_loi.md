# BÁO CÁO BÀI TẬP N3 – VƯỜN ƯƠM MẦM XANH

## 1. Chuyển đổi CSS sang Mobile-first

- Chuyển bố cục `.site-header` mặc định thành dạng cột
- Đặt `.plant-card` mặc định có `flex-basis: 100%`
- Tại màn hình từ 768px, chuyển header sang hàng ngang và đặt `flex-basis: 48%` cho thẻ cây
- Tại màn hình từ 1024px, đặt `flex-basis: 23%` cho thẻ cây
- Chuyển các truy vấn `max-width` thành `min-width`
- Sắp xếp các khối `@media` theo thứ tự tăng dần: 768px rồi 1024px

## 2. Số quy tắc flex-basis áp dụng cho một thẻ cây

| Kích thước màn hình | Trước khi sửa | Sau khi sửa |
|---|---:|---:|
| 390px | 3 | 1 |
| 1280px | 1 | 3 |

## 3. Kết quả đo giao diện

### 3.1. Chiều cao header

| Kích thước màn hình | Trước khi sửa | Sau khi sửa |
|---|---:|---:|
| 390px | 112px | 112px |
| 768px | 70.4px | 70.4px |
| 1024px | 70.4px | 70.4px |
| 1280px | 70.4px | 70.4px |

### 3.2. Chiều rộng thẻ cây

| Kích thước màn hình | Trước khi sửa | Sau khi sửa |
|---|---:|---:|
| 390px | 358px | 358px |
| 768px | 353.3px | 353.3px |
| 1024px | 228.2px | 228.2px |
| 1280px | 287px | 287px |

## 4. Kết luận

Đã chuyển CSS từ Desktop-first sang Mobile-first, sử dụng hai breakpoint 768px và 1024px. Bố cục được thiết lập để hiển thị một thẻ cây trên điện thoại, hai thẻ trên màn hình từ 768px và bốn thẻ trên màn hình từ 1024px trở lên.