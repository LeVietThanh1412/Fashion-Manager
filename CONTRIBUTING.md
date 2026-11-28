# Đóng góp cho Fashion Manager

## Chuẩn bị môi trường

Làm theo [README](README.md) để dựng MySQL 8.0.31+, tạo `dev.local.env` riêng, khởi tạo schema demo và tạo tài khoản quản trị đầu tiên. Dùng database phát triển riêng có tên theo quy ước `fashion_dev_*`. Đọc [INTEGRATION.md](INTEGRATION.md) khi tích hợp API và [DEPLOYMENT.md](DEPLOYMENT.md) khi chỉnh Render, Pages hoặc kết nối MySQL.

## Luồng sửa và kiểm thử

| Thay đổi | Nơi sửa và điều cần xác minh |
| --- | --- |
| Nghiệp vụ hoặc endpoint | Đọc [router](backend/app/routers), [repository](backend/app/repositories) và truy vấn trong [sql/app](sql/app). Kiểm tra trường hợp hợp lệ, dữ liệu thiếu và yêu cầu từ sai phạm vi. |
| Quyền và tài khoản | Dùng ít nhất hai ngữ cảnh phù hợp, ví dụ quản trị hệ thống và nhân viên chỉ thuộc một cửa hàng. Cập nhật [ma trận quyền](reports/permissions.md) khi quyền thay đổi. |
| Schema, seed hoặc SQL | Đọc [sql/README.md](sql/README.md). Xác nhận khởi tạo trên DB trống, checksum schema và tác động tới báo cáo/tồn kho. Dùng data demo cho dữ liệu mới và đưa các bước kiểm tra vào PR. |
| Frontend tĩnh | Cập nhật [frontend](frontend). Kiểm tra dashboard và trạng thái loading/error, 401/403, cấu hình API tại local và ứng xử trên màn hình nhỏ. |
| Deploy | Kiểm tra artifact chỉ có tài nguyên frontend, API URL dùng HTTPS ở Pages, CORS cho đúng origin và health check của backend sau deploy nếu được phép. |

```powershell
python -m pytest backend/tests -q
node --test frontend/tests/api.test.cjs
python scripts/check_queries.py
```

Khi chạm truy vấn runtime hoặc vòng đời DB, chạy test MySQL chuyên biệt theo [README](README.md). Bộ test đó yêu cầu opt in và MySQL cô lập trên cổng test `3308`. Dùng giao dịch demo để kiểm tra các thay đổi về tồn kho, thanh toán, điều chuyển và quyền truy cập liên cửa hàng khi có liên quan.

## Gửi pull request

Tạo nhánh từ `main`. Ghi lớp bị thay đổi, phiên bản DB/Python, lệnh test và tác động tới dữ liệu đã có trước PR. Với thay đổi giao diện, đính kèm ảnh chụp từ dữ liệu demo. Giữ file môi trường, khóa, log, database dump và dữ liệu thật ngoài commit. Xem [LICENSE](LICENSE) và cách [báo cáo bảo mật](SECURITY.md).
