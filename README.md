# W4GZ History Abyss

Trang lịch sử tương tác của W4GZ: 90 sự kiện (2022 → 10/2026) xếp thành 24 nhánh trên 9 tầng trời, từ Bình Minh (0 m) xuống Rìa Ánh Sáng (13.8 B ly).

## Chạy

Chỉ một file tĩnh: mở `index.html` trong trình duyệt. Không cần build.

## Tính năng

- 9 tầng trời theo chủ đề, mỗi tầng một dải màu riêng; cảnh nền được một bàn tay vẽ từng nét khi cuộn tới
- 90 sự kiện, mỗi sao có tên ngắn; rê chuột để xem tên đầy đủ, bấm để mở khung chi tiết (nguyên văn sử liệu + các sự kiện cùng nhánh)
- Dải gia phả 24 nhánh (cuộn ngang, nút ‹ ›), lọc và làm sáng một nhánh
- Đảo chiều hành trình (Mới → Cũ / Cũ → Mới), tự động trôi, con trỏ Bé Sao

## Dữ liệu

- Nguồn: `W4GZ History - Work in progress.xlsx` (tab Raw Timeline)
- Một số ngày được đối chiếu theo https://www.w4gz.com/history (ghi chú trong khung chi tiết)
- Các mốc có dấu `!` là chưa rõ ngày hoặc cần xác minh

## Ghi chú kỹ thuật

- Tailwind CSS v3.4.17 đã được build sẵn và nhúng trong `<style id="tailwind-build">` (không dùng CDN). Nếu thêm class Tailwind mới, cần build lại phần CSS này.
- Font: Google Fonts (Be Vietnam Pro, Cormorant Garamond, JetBrains Mono).
