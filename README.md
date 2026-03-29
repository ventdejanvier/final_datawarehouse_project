# Giới thiệu

Đề tài xây dựng Data Warehouse hoàn chỉnh trên nền cơ sở dữ liệu mẫu **Sakila** — mô phỏng hệ thống cho thuê DVD. Dự án bao gồm toàn bộ vòng đời của một DW: thiết kế schema, tích hợp dữ liệu (ETL), mô hình hóa đa chiều và truy vấn phân tích.

---

## Cấu trúc thư mục

```
sakila-data-warehouse
├── Design/                            # Thiết kế schema Data Warehouse (star schema, ERD)
├── SQL/                               # Script DDL tạo cơ sở dữ liệu kho
├── Data/                              # Dữ liệu nguồn và staging
├── Integration Sakila DataWarehouse/  # Script ETL nạp dữ liệu từ Sakila vào DW
├── Sakila Analysic Multidimensional/  # Phân tích OLAP đa chiều (cube, dimension, measure)
└── Analysis/                          # Truy vấn SQL phân tích và báo cáo
```

---

## Tổng quan

Cơ sở dữ liệu Sakila mô phỏng hoạt động của một cửa hàng cho thuê DVD với các thực thể như phim, diễn viên, khách hàng, cửa hàng, giao dịch thuê và thanh toán. Dự án này chuyển đổi nguồn dữ liệu quan hệ (OLTP) đó thành một Data Warehouse theo mô hình chiều, phục vụ cho Business Intelligence và phân tích OLAP.

Quy trình thực hiện theo các bước chuẩn của DW:

1. **Thiết kế** — Mô hình hóa star schema với các bảng fact và dimension (phim, khách hàng, cửa hàng, ngày tháng, ...)
2. **ETL / Tích hợp** — Trích xuất dữ liệu từ Sakila, chuyển đổi theo schema DW và nạp vào kho
3. **Phân tích đa chiều** — Định nghĩa OLAP cube, thực hiện slice/dice theo các chiều dữ liệu
4. **Phân tích** — Các truy vấn nghiệp vụ về xu hướng thuê phim, doanh thu, khách hàng và hiệu suất cửa hàng

---

## Công nghệ sử dụng

- **T-SQL / SQL Server** — ngôn ngữ chính cho DDL, ETL và truy vấn phân tích
- **Sakila** — cơ sở dữ liệu OLTP nguồn (ban đầu là MySQL sample DB, được điều chỉnh cho SQL Server)

---

## Hướng dẫn cài đặt

### Yêu cầu

- SQL Server (hoặc engine tương thích hỗ trợ T-SQL)
- Một instance cơ sở dữ liệu Sakila đang hoạt động

### Các bước thực hiện

1. Clone repository về máy:
   ```bash
   git clone https://github.com/ventdejanvier/sakila-data-warehouse.git
   cd sakila-data-warehouse
   ```

2. Xem qua thiết kế schema trong thư mục `Design/` trước khi chạy bất kỳ script nào.

3. Chạy các script DDL trong `SQL/` để tạo schema của Data Warehouse.

4. Thực thi các script ETL trong `Integration Sakila DataWarehouse/` để nạp dữ liệu từ Sakila vào DW.

5. Sử dụng các script trong `Sakila Analysic Multidimensional/` và `Analysis/` để khám phá và phân tích dữ liệu.

---

## Các nội dung phân tích chính

- Xu hướng thuê phim theo thời gian (tháng, quý, năm)
- Phân tích doanh thu theo cửa hàng, thể loại phim và nhóm khách hàng
- Phim và diễn viên có hiệu suất cao nhất
- Hành vi khách hàng và mô hình thanh toán
- So sánh hiệu quả hoạt động giữa các cửa hàng

---

## Nguồn dữ liệu

Dự án sử dụng cơ sở dữ liệu mẫu **Sakila**, được phát triển bởi Mike Hillyer thuộc nhóm tài liệu MySQL AB. Đây là dataset mô phỏng một công ty cho thuê DVD, được sử dụng rộng rãi trong học tập SQL và thiết kế cơ sở dữ liệu.

Tham khảo: [MySQL Sakila Documentation](https://dev.mysql.com/doc/sakila/en/)
