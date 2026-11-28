**Bước 1: Rà soát phát hiện lỗi (trình bày bảng ngắn).**

Chỉ ra thành phần C.R.A.F.T bị thiếu hoặc yếu ở P1, P2, P3.

**Bước 1: Rà soát lỗi**

| Mục | Thiếu hoặc lỗi |
|---|---|
| P1 | Chỉ có Action mơ hồ. Thiếu **Context** (màn hình, tình huống), **Role**, **Format** (giới hạn ký tự) và **Tone**. |
| P2 | **Format** yếu: "Ngắn gọn" không có số ký tự. **Context** yếu: chỉ ghi tổng 80.000đ, thiếu quy tắc nút và tiền món. |
| P3 | Thiếu **Role**. **Context** chưa nêu tiền món hiện tại (64.000đ), nên AI dễ tính sai. |
| D1 | Sai số tiền: ghi mua thêm **26.000đ**, đúng phải là 100.000 − 64.000 = **36.000đ**. Ngoài ra dài 64 ký tự, vượt 4 ký tự so với giới hạn 60. |
| D2 | Dài 43 ký tự, **vượt 23 ký tự** so với giới hạn 20. |
| D3 | Vi phạm **#9**: đổ lỗi cho khách ("vì bạn đặt quá muộn"), dùng mã vô nghĩa ("Lỗi 503"), thiếu lối ra (không gợi ý hành động tiếp). |

**Chỉ ra lỗi trong 3 bản nháp: D1 tính sai số tiền nào? D2 vượt bao nhiêu ký tự? D3 vi phạm Heuristic nào (đổ lỗi người dùng, dùng mã lỗi vô nghĩa, thiếu lối ra)?**
```
- D1: Tính sai số tiền cần mua thêm: AI ghi 26.000đ, đúng phải là 100.000 − 64.000 = 36.000đ.
- D2: Dài 43 ký tự, vượt giới hạn 20 ký tự là 23 ký tự.
- D3: Vi phạm Heuristic #9 ở cả ba điểm: đổ lỗi cho người dùng ("vì bạn đặt quá muộn"), dùng mã lỗi vô nghĩa ("Lỗi 503") và thiếu lối ra (không gợi ý hành động tiếp theo như tìm quán tương tự). 
```

**Bước 2: Chuẩn hóa Prompt và Viết lại 3 nội dung.**

Viết lại P1 thành prompt hoàn chỉnh đủ 5 thành phần C.R.A.F.T, có chỉ định giới hạn ký tự ở Format.
```text
- Context: Màn hình Giỏ hàng ShopeeFood, quán vừa đóng cửa khi khách bấm Đặt đơn, giỏ có 1 Phở bò tái 64.000đ, phí giao 16.000đ. 
- Role: Senior UX Copywriter. 
- Action: Viết 3 phương án thông báo quán đóng cửa kèm gợi ý hành động tiếp theo. 
- Format: Tối đa 60 ký tự, tính cả dấu cách và dấu câu, không có mã lỗi kỹ thuật. 
- Tone: Thân thiện, rõ ràng, không đổ lỗi cho khách.
```

**Sửa lại D1: Điền đúng số tiền món cần mua thêm (36.000đ) để giảm 15.000đ ship ($\le 60$ ký tự).**
```text
- Mua thêm 36.000đ tiền món để giảm 15.000đ phí giao hàng
```

**Sửa lại D2: Viết ngắn gọn thể hiện hành động và tổng thanh toán 80.000đ ($\le 20$ ký tự).**
```text
- Đặt món - 80.000đ → 17/20 ký tự
```
**Sửa lại D3: Thông báo quán đóng cửa bằng ngôn ngữ tự nhiên, không đổ lỗi, gợi ý tìm quán tương tự ($\le 60$ ký tự).
Ghi chú số ký tự thực tế đếm được sau mỗi câu viết lại.**
```text
- Quán vừa đóng cửa. Xem quán tương tự gần bạn?
```