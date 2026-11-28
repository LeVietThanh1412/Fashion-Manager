# Chính sách bảo mật

## Phạm vi

Fashion Manager dùng FastAPI, MySQL và frontend tĩnh. Theo [cấu hình triển khai](DEPLOYMENT.md), GitHub Pages phục vụ frontend và backend có thể chạy trên Render với cơ sở dữ liệu được cấu hình riêng. API xử lý hồ sơ nhân viên, phân công, giao dịch bán hàng, tồn kho, phiếu điều chuyển và dữ liệu khách hàng.

| Khu vực | Yêu cầu bảo mật |
| --- | --- |
| [Xác thực](backend/app/core/authentication.py) và [quyền](reports/permissions.md) | API tự kiểm tra phiên, vai trò và phạm vi cửa hàng/kho. Đổi mật khẩu, khóa tài khoản hoặc thu hồi phân công phải có hiệu lực theo quy tắc ghi trong README. |
| Đơn bán, điều chuyển và tồn kho | Thao tác ghi phải thuộc đúng phạm vi phân công. Xem xét ảnh hưởng của yêu cầu lặp lại, giao dịch bị ngắt và số lượng tồn khi cập nhật dữ liệu. |
| [Query Explorer](backend/app/routers/query_explorer.py) | Chỉ người có `queries.execute` cấp hệ thống được thực thi truy vấn học thuật có sẵn. Dữ liệu đầu vào từ trình duyệt phải nằm trong phạm vi API cho phép. |
| [SQL và vòng đời schema](sql/README.md) | Quyền DB phục vụ runtime tách theo nhu cầu. Thao tác reset chỉ dùng với database phát triển cục bộ đã xác minh. |
| [Deploy](.github/workflows/deploy.yml) và kết nối DB | DB credentials, khóa token và CA cấu hình ở backend hoặc CI cần thiết. Artifact Pages chỉ cần URL API công khai. Kiểm tra CORS theo origin và cấu hình xác minh TLS của môi trường. |

Ưu tiên các báo cáo về vượt phạm vi phân quyền, lộ dữ liệu phiên/khách hàng, sửa số tồn hoặc giao dịch từ ngoài phạm vi, đọc dữ liệu SQL trái phép và bí mật bị đưa vào trang tĩnh hay log.

## Báo cáo riêng

Dùng [Security Advisories](https://github.com/LeVietThanh1412/Fashion-Manager/security/advisories) nếu nút **Report a vulnerability** có sẵn, hoặc gửi [thanhdevuetvnu2024@gmail.com](mailto:thanhdevuetvnu2024@gmail.com). Ghi commit, phiên bản schema, endpoint hoặc script, vai trò và phạm vi của tài khoản giả, rồi mô tả kết quả quan sát được. Che số điện thoại, giá trị token, DSN, mật khẩu, dữ liệu khách hàng và mã nội bộ trong ví dụ.

Dùng database phát triển với dữ liệu demo và tài khoản tự tạo để kiểm tra. Giữ chi tiết báo cáo ngoài issue công khai. Lỗi giao diện hoặc lỗi vận hành thông thường đi theo [hướng dẫn đóng góp](CONTRIBUTING.md).
