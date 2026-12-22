# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:** Trần Tùng Dương
- **Lớp:** CNTT03
- **Link repository:** https://github.com/duong20082007/CNTT03_CTDL-GT_H01
- **Hệ điều hành (Windows/macOS):** Windows
- **Phiên bản Python (gõ `python --version`):** 

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_may | O(n) | Vòng lặp for duyệt tuần tự qua tối đa n phần tử của ds_may để so sánh ma_bao_hanh|
| loc_trung | O(n^2) | Vòng lặp for chạy n lần, mỗi lần lại dùng toán tử not in để duyệt tìm trong ket_qua |
| goi_het | O(n^2) | Vòng lặp while chạy n lần, mỗi lần gọi ds_cho.pop(0)` phải dịch toàn bộ các phần tử còn lại sang trái một ô. |

## 4.2. Hàng máy chờ kiểm tra

> Chấm trực tiếp trên file phonedoc/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch bảo hành có nút Hoàn tác

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [x] huy_bao_hanh
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_bao_hanh, huy_bao_hanh xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file phonedoc/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
PDDP

```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range

```

### b) Nguyên nhân
cũ chỉ kiểm tra len(ma) == 1 nên bỏ sót chuỗi rỗng "". Với chuỗi đối xứng có độ dài chẵn (như "PDDP"), sau khi cắt hai đầu nhiều lần chuỗi sẽ trở thành "" và lệnh ma[0] ném lỗi IndexError
 