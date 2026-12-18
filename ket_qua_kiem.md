# Phiếu ghi kết quả kiểm

Họ tên: Hồ Gia Bảo
Lớp: CNTT 1
Ngày kiểm: 17/12/2026
Trình duyệt và phiên bản: Chromium 150 (Electron 43.8.9)

Ghi điều bạn đọc được trên máy của mình, không chép từ tài liệu hướng dẫn.

| Việc kiểm | Kết quả của tôi |
|---|---|
| `python kiem_tra.py`: số mục đạt trên tổng số mục | 65/65 mục đạt |
| Trình kiểm W3C: số lỗi, số cảnh báo | Chưa kiểm được bằng API vì trang W3C chặn truy cập bằng Cloudflare (403); chưa tự ghi số lỗi/cảnh báo |
| Gửi thử 1, để trống mọi ô: con trỏ dừng ở ô nào | Ô Họ tên (`ho-ten`) |
| Gửi thử 2, mật khẩu gõ 7 ký tự: con trỏ dừng ở ô nào | Ô Mật khẩu (`mat-khau`) |
| Gửi thử 3, điền đủ và đúng: thanh địa chỉ hiện gì sau khi bấm | `file:///C:/dat-mua` |
| Gửi thử 4, đổi tạm `method` thành `get` rồi gửi như lần 3: thanh địa chỉ hiện gì, mật khẩu có nằm trên đó không | `file:///C:/dat-mua?ho_ten=L%C3%AA+Minh+Th%C6%B0&email=minhthu%40example.com&mat_khau=maytrang26&so_dien_thoai=0912345678&so_luong=1&ngay_nhan=2026-12-05&thanh_toan=tien_mat&dich_vu=goi_qua&tinh_thanh=da_nang&ghi_chu=`; mật khẩu `maytrang26` có nằm trên thanh địa chỉ |
| Ngăn Accessibility: số vùng và tên vai trò từng vùng | 5 vùng: banner, navigation, main, complementary, contentinfo |
| Ngăn Accessibility: tên của ô mật khẩu | Mật khẩu |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | 390 px: không cuộn ngang (375 px cả chiều rộng cuộn và chiều rộng khung); 1280 px: không cuộn ngang (1265 px cả chiều rộng cuộn và chiều rộng khung) |

Một điều tôi phải sửa sau khi kiểm (nếu có): Không sửa thêm; đã kiểm tra và giữ `method="post"` trong tệp.
