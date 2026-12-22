# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên: Phạm Thành Đạt**
- **Lớp: HN_KS25_CNTT3**
- **Link repository: [github.com/phdat369/HN_KS25_CNTT3_CTDL-GT_H01.git](https://github.com/phdat369/HN_KS25_CNTT3_CTDL-GT_H01.git)**
- **Hệ điều hành (Windows/macOS): Window**
- **Phiên bản Python (gõ `python --version`): 3.13**

## 4.1. Phân tích độ phức tạp

| Hàm         | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu)                                    |
| ------------ | --------------------------------------- | ----------------------------------------------------- |
| tim_don_giat | O(n)                                    | Phải duyệt cả danh sách để tìm mã đơn giặt |
| loc_trung    | O(n)                                    | Vì phải duyệt cả danh sách để kiểm tra        |
| goi_het      | O(n)                                    | Vì phải duyệt cả danh sách                       |

## 4.2. Hàng đơn giặt chờ giặt

> Chấm trực tiếp trên file cleanpro/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [X] enqueue
- [X] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [X] size

## 4.3. Lịch nhận đồ có nút Hoàn tác

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [X] huy_nhan
- [X] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [X] hoan_tac đẩy thao tác vào _lam_lai
- [X] lam_lai
- [X] dat_nhan, huy_nhan xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file cleanpro/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
""
```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range
```

### b) Nguyên nhân

(Viết 1-2 câu – xoá dòng này)

Chưa có trường hợp check người dùng truyền vào là rỗng, nếu là rỗng thì vẫn tính là đối xứng
