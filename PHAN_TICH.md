# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các bưu cục | Không cần nhập thêm | In `<STT>. <tên bưu cục>: <n> bưu phẩm` cho từng bưu cục | Bưu cục rỗng in `0 bưu phẩm` |
| 2. Nhận bưu phẩm | Số bưu cục (`str` số nguyên `1..k`), Mã bưu phẩm (`str`, `VP` + 4 chữ số), Giờ nhận `HH:MM` (`str`, `06:00..21:00`) | `Đã nhận <MÃ> tại bưu cục <TÊN>` và thêm vào cuối bưu cục đó (giữ danh sách đã xếp) | Kiểm tra theo đúng thứ tự: (1) Bưu cục sai -> `Lỗi: Bưu cục phải từ 1 đến <k>` (kể cả khi mã/giờ sai); (2) Mã sai -> `Lỗi: Mã bưu phẩm phải có dạng VP và 4 chữ số`; (3) Mã trùng ở bất kỳ bưu cục nào -> `Lỗi: Mã bưu phẩm đã có: <MÃ>`; (4) Giờ sai -> `Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00`; (5) Sớm hơn bưu phẩm cuối của bưu cục -> `Lỗi: Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (<giờ>)` |
| 3. Xem bảng kê chung | Không cần nhập thêm | In danh sách gộp dạng `<STT>. <giờ> \| <mã>` và dòng `Tổng <n> bưu phẩm, <c> phép so sánh`; không sửa dữ liệu bưu cục | Không bưu cục hoặc tất cả rỗng -> 0 dòng, `Tổng 0 bưu phẩm, 0 phép so sánh`; 1 bưu cục -> trả list mới khác tham chiếu |
| 4. Xem bưu phẩm trong khung giờ | Giờ bắt đầu (`str`), Giờ kết thúc (`str`) | In các bưu phẩm có `start <= giờ <= end` (tính cả hai đầu) | Giờ sai định dạng/ngoài `06:00..21:00` -> `Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00`; `start > end` -> `Lỗi: Giờ bắt đầu không được muộn hơn giờ kết thúc`; Không có bưu phẩm nào khớp -> `Không có bưu phẩm trong khung giờ này` |
| 5. Thoát / Menu chính | Lựa chọn menu chính (`str`: `"1"`..`"5"`) | Chọn `5`: in `Tạm biệt!` và thoát | Chọn khác `1..5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `offices = make_offices()`.
2. Lặp vô hạn cho đến khi người dùng chọn `5`:
   - Gọi `show_menu()` in menu chính (`1`–`5`).
   - Đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
   - **Nếu `choice == "1"`**: duyệt `offices`, in số bưu phẩm của từng bưu cục.
   - **Nếu `choice == "2"`**: đọc số bưu cục, mã bưu phẩm, giờ nhận; gọi `add_parcel(...)` trong `try ... except ValueError` -> hợp lệ in `Đã nhận <MÃ> tại bưu cục <TÊN>`, lỗi in `Lỗi: <thông báo>`.
   - **Nếu `choice == "3"`**: gọi `rows, count = merge_all(offices)`, in `show_rows(rows)` và `Tổng <n> bưu phẩm, <c> phép so sánh`.
   - **Nếu `choice == "4"`**: đọc giờ bắt đầu và kết thúc; gọi `in_window(...)` trong `try ... except ValueError` -> nếu rỗng in `Không có bưu phẩm trong khung giờ này`, ngược lại gọi `show_rows(rows)`, lỗi in `Lỗi: <thông báo>`.
   - **Nếu `choice == "5"`**: in `Tạm biệt!` và `break`.
   - **Khác**: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

### Giải thuật `merge_all(offices)` từng bước
- **B1**: Khởi tạo `merged = []` và `total_comparisons = 0`.
- **B2**: Duyệt lần lượt từng bưu cục `(_, parcels)` trong `offices`:
  - Gọi `merged, count = merge_two(merged, parcels)` (trong đó `merge_two` dùng hai chỉ số `i`, `j`, đếm mỗi lần so sánh `left[i][0] <= right[j][0]`, lấy phần tử nhỏ hơn hoặc bằng từ `left`, rồi nối phần dư của hai bên thành **list mới**).
  - Cộng dồn `total_comparisons += count`.
- **B3**: Trả về `(merged, total_comparisons)`.

### Lưu đồ `merge_all`
```mermaid
flowchart TD
    A["Bắt đầu merge_all(offices)"] --> B["merged = []; total_comparisons = 0"]
    B --> C{"Còn bưu cục chưa trộn?"}
    C -- Sai --> F["Trả về (merged, total_comparisons)"]
    C -- Đúng --> D["Lấy parcels của bưu cục tiếp theo"]
    D --> E["merged, count = merge_two(merged, parcels); total_comparisons += count"]
    E --> C
```

### Chạy tay trên dữ liệu mẫu
Dữ liệu mẫu:
1. **Cầu Giấy**: `[("07:10", "VP1001"), ("08:40", "VP1004"), ("10:05", "VP1007")]`
2. **Hà Đông**: `[("07:10", "VP1002"), ("09:00", "VP1005")]`
3. **Long Biên**: `[("06:55", "VP1003"), ("08:40", "VP1006"), ("11:30", "VP1008")]`

| Bước | Trộn | Số phép so sánh bước này | Tổng so sánh | Danh sách `merged` sau bước |
|---|---|---|---|---|
| Sau bưu cục 1 (Cầu Giấy) | `[]` với Cầu Giấy | `0` (vòng `while` không chạy, chép thẳng 3 phần tử) | **`0`** | `[07:10 VP1001, 08:40 VP1004, 10:05 VP1007]` |
| Sau bưu cục 2 (Hà Đông) | `merged` (3) với Hà Đông (2) | `4` (`07:10<=07:10` Đ, `08:40<=07:10` S, `08:40<=09:00` Đ, `10:05<=09:00` S; nối `VP1007`) | **`4`** | `[07:10 VP1001, 07:10 VP1002, 08:40 VP1004, 09:00 VP1005, 10:05 VP1007]` |
| Sau bưu cục 3 (Long Biên) | `merged` (5) với Long Biên (3) | `7` (`07:10<=06:55` S, `07:10<=08:40` Đ, `07:10<=08:40` Đ, `08:40<=08:40` Đ, `09:00<=08:40` S, `09:00<=11:30` Đ, `10:05<=11:30` Đ; nối `VP1008`) | **`11`** | `[06:55 VP1003, 07:10 VP1001, 07:10 VP1002, 08:40 VP1004, 08:40 VP1006, 09:00 VP1005, 10:05 VP1007, 11:30 VP1008]` |

## 4. Quy định cùng giờ

Trong `merge_all`, ta trộn theo đúng thứ tự danh sách bưu cục từ đầu đến cuối: ở bước thứ `t`, mọi bưu phẩm thuộc các bưu cục `1 .. t-1` đều nằm ở đối số **`left`** (`merged`), còn bưu cục thứ `t` nằm ở đối số **`right`** (`parcels`).
Trong `merge_two(left, right)`, điều kiện chọn bên trái là **`left[i][0] <= right[j][0]`** (dùng `<=` chứ không phải `<`). Do đó khi hai bưu phẩm có **cùng giờ nhận** (`left[i][0] == right[j][0]`), phép so sánh trả về `True` nên phần tử thuộc `left` (tức bưu cục đứng trước) luôn được đưa vào kết quả trước phần tử thuộc `right` (bưu cục đứng sau).
- Ví dụ: `VP1001` (Cầu Giấy, `07:10`) đứng trước `VP1002` (Hà Đông, `07:10`); `VP1004` (Cầu Giấy, `08:40`) đứng trước `VP1006` (Long Biên, `08:40`).

## 5. Chi phí khi có k bưu cục

Giả sử có `k` bưu cục, mỗi bưu cục có `m` bưu phẩm (tổng `N = k · m`).
- Khi trộn lần lượt từng bưu cục vào `merged`:
  - Lần 1: chép `m` phần tử (`merged` dài `m`).
  - Lần 2: trộn `m` với `m` -> chép `2m` phần tử (`merged` dài `2m`).
  - Lần 3: trộn `2m` với `m` -> chép `3m` phần tử (`merged` dài `3m`).
  - ...
  - Lần `k`: trộn `(k - 1)m` với `m` -> chép `k·m` phần tử.
- **Tổng số phần tử được chép**:
  $$m + 2m + 3m + \dots + km = m \cdot \frac{k(k + 1)}{2} \approx \frac{k^2 m}{2} = \Theta(k \cdot N)$$
  Bưu phẩm của các bưu cục đầu bị sao chép đi sao chép lại tới `k` lần.
- **Cách trộn khác tốn ít chi phí hơn (Trộn theo cặp / chia để trị như Merge sort)**:
  Thay vì dồn từng bưu cục một vào một danh sách phình to dần, ta **trộn từng cặp bưu cục kề nhau** theo nhiều vòng (vòng 1 trộn `(BC1, BC2)`, `(BC3, BC4)`, ... thành `k/2` danh sách dài `2m`; vòng 2 trộn từng cặp tiếp thành `k/4` danh sách dài `4m`; lặp lại khoảng $\lceil \log_2 k \rceil$ vòng cho đến khi còn 1 bảng kê chung).
  - Mỗi vòng chỉ chép đúng `N = k · m` phần tử, tổng cộng khoảng **$O(k \cdot m \log k) = O(N \log k)$** (giảm rất mạnh từ $k^2 m / 2$ xuống $k m \log_2 k$ khi `k` lớn) mà vẫn giữ nguyên tính ổn định (bưu cục trái đứng trước bưu cục phải khi cùng giờ).
  - *(Một cách khác cùng độ phức tạp $O(N \log k)$ là dùng min-heap kích thước `k` lưu phần tử đầu `(giờ, chỉ_số_bưu_cục, chỉ_số_phần_tử)` của mỗi bưu cục.)*
