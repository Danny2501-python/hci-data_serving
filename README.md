# HCI Data Serving

<picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="assets/project-cover-motion.webp">
  <img src="assets/project-cover.webp" alt="Data tables flowing into an analytics dashboard">
</picture>

Dự án dbt phục vụ lớp phân tích và báo cáo. Mã nguồn tập trung vào khai báo nguồn, biến đổi SQL, mô hình báo cáo và kiểm thử dữ liệu.

| Thư mục | Nội dung |
| --- | --- |
| [models](models/) | Mô hình SQL và khai báo nguồn |
| [seeds](seeds/) | Dữ liệu tham chiếu dùng trong dbt |
| [tests](tests/) | Kiểm thử dữ liệu |
| [analyses](analyses/) | Truy vấn phân tích và đối chiếu |

## Chạy dbt

Sử dụng profile và môi trường dữ liệu được cấp quyền. Từ thư mục dự án, dùng `dbt run` để chạy mô hình và `dbt test` để kiểm thử. Xem [tài liệu dbt](https://docs.getdbt.com/docs/introduction) để biết cách cấu hình profile và chọn mô hình.

## HCI platform components

- [Data ingestion and orchestration](https://github.com/Danny2501-python/hci-data_ops)
- [Kubernetes infrastructure](https://github.com/Danny2501-python/hci-infrastructure)
