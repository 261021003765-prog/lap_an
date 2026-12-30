# lap_an
bai thuc hanh 7
## Mô tả bài toán
- **Bài mẫu:** Thẻ thành viên quán cà phê (giới thiệu hạng A/B, chọn hạng, nhập hóa đơn, tính tiền sau giảm giá làm tròn đến đồng).
- **Đầu vào:** Hạng thẻ (`A` hoặc `B`), tổng hóa đơn nguyên không âm (đồng).
- **Đầu ra:** Số tiền phải trả sau giảm giá (đồng, làm tròn).

## Sơ đồ gọi hàm
```text
main()
 ├── chon_hang_the()
 │    └── gioi_thieu_hang_the()
 └── tinh_tien_sau_giam(hang, tong_tien)
