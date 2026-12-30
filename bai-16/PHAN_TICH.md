# Phân tích và thiết kế: đối soát hóa đơn gộp với hai sổ

## 1. Input / Output

| Hàm | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `match_brute(rooms, extras, invoice)` | `rooms`: `list[int]` (sổ tiền phòng); `extras`: `list[int]` (sổ phụ thu); `invoice`: `int`. **Không cần xếp** | `(i, j)` **đầu tiên** theo thứ tự `i` rồi `j` với `rooms[i] + extras[j] == invoice` | Bẫy 1: một sổ rỗng → `None`. Bẫy 2: `[400], [400], 800` → `(0, 0)` (khác sổ được ghép); `[400, 400], [100], 800` → `None` (không ghép hai khoản cùng sổ). Bẫy 3: hóa đơn quá lớn/nhỏ → `None`. Bẫy 4: trả cặp hợp lệ (có thể khác hai hàm kia). Bẫy 5: `O(n·m)` → không dùng khi `n = m = 200.000` |
| `match_two_pointers(rooms, extras, invoice)` | Hai list **đã xếp tăng dần**, độ dài `n`, `m` có thể khác nhau; `invoice`: `int` | `((i, j), steps)` với `rooms[i] + extras[j] == invoice`; `steps` = số lần tính tổng | Bẫy 1: sổ nào rỗng cũng → `(None, 0)` vì điều kiện dừng xét **từng con trỏ với sổ của nó** (`left < len(rooms)` và `right >= 0`). Bẫy 2: `[400], [400], 800` → `((0, 0), 1)`; `[400, 400], [100], 800` → `(None, 2)`. Bẫy 3: `steps <= n + m`. Bẫy 4: có thể trả cặp khác brute/hash nhưng hợp lệ. Bẫy 5: ≤ `n + m` bước → ~0,13 giây |
| `match_hash(rooms, extras, invoice)` | Hai list bất kỳ (**không cần xếp**), `invoice`: `int` | `(i, j)` với `rooms[i] + extras[j] == invoice`; `j` là **vị trí đầu tiên** của khoản phụ thu đó | Bẫy 1: một sổ rỗng → `None`. Bẫy 2: `[400], [400], 800` → `(0, 0)`; `[400, 400], [100], 800` → `None`. Bẫy 3: `None`. Bẫy 4: cặp hợp lệ. Bẫy 5: mỗi sổ duyệt đúng một lượt → ~0,26 giây |
| `match_line(rooms, extras, invoice)` | Hai list đã xếp (dùng `match_two_pointers`), `invoice`: `int` | `"Hóa đơn <v>: tiền phòng <r> + phụ thu <e>, <steps> bước"` | Không khớp hoặc sổ rỗng: `"Hóa đơn <v>: không khớp, <steps> bước"` (với sổ rỗng `steps = 0`) |

**Nhận xét quan trọng về Bẫy 4:** `match_brute` duyệt `i` tăng dần rồi `j` tăng dần, còn `match_hash` duyệt `i` tăng dần và tra **vị trí đầu tiên** của `invoice - rooms[i]` trong `extras` → hai hàm luôn trả **cùng một cặp** `(i nhỏ nhất, j nhỏ nhất trong các j khớp với i đó)`. `match_two_pointers` bắt đầu từ `j = m - 1` nên có thể trả một cặp hợp lệ **khác**. Vì vậy khi đối chiếu chỉ so tính hợp lệ (`0 <= i < len(rooms)`, `0 <= j < len(extras)`, `rooms[i] + extras[j] == invoice`) và cùng kết luận khớp/không khớp, không so `==` giữa cả ba hàm.

## 2. Ba giải pháp (ý tưởng, các bước)

### 2.1. Vét cạn (`match_brute`) — bản đối chiếu
- **B1.** `for i, room_price in enumerate(rooms)`.
- **B2.** `for j, extra_price in enumerate(extras)`.
- **B3.** Nếu `room_price + extra_price == invoice` → trả `(i, j)` (cặp đầu tiên).
- **B4.** Hết hai vòng → `None`.
Đúng trên mọi dữ liệu (kể cả chưa xếp), nhưng `n·m` phép cộng: với `n = m = 200.000` là `4×10¹⁰` phép, không chạy được.

### 2.2. Hai con trỏ trên hai list (`match_two_pointers`)
- **B1.** `left = 0` (đầu `rooms`), `right = len(extras) - 1` (cuối `extras`), `steps = 0`.
- **B2.** Nếu `left >= len(rooms)` **hoặc** `right < 0` → dừng, trả `(None, steps)` (mỗi con trỏ so với **sổ của nó**, nên một sổ rỗng dừng ngay với `0` bước).
- **B3.** `steps += 1`; `total = rooms[left] + extras[right]`.
- **B4.** So sánh với `invoice`:
  - `total == invoice` → trả `((left, right), steps)`;
  - `total < invoice` → `left += 1` (bỏ khoản tiền phòng nhỏ nhất còn lại);
  - `total > invoice` → `right -= 1` (bỏ khoản phụ thu lớn nhất còn lại).
- **B5.** Quay lại B2. Mỗi bước loại bỏ đúng một khoản nên `steps <= n + m`.

### 2.3. Bảng băm (`match_hash`)
- **B1.** `extra_positions = {}`.
- **B2.** Duyệt `extras` một lượt: nếu `extra_price not in extra_positions` thì `extra_positions[extra_price] = j` (lưu **vị trí đầu tiên**, không ghi đè).
- **B3.** Duyệt `rooms` một lượt: `needed = invoice - room_price`; nếu `needed in extra_positions` → trả `(i, extra_positions[needed])`.
- **B4.** Hết vòng → `None`.
Không xếp lại sổ, không cần hai sổ đã xếp, mỗi sổ đi đúng một lượt: `O(n + m)` thời gian, `O(m)` bộ nhớ phụ.

## 3. Lưu đồ và chạy tay hai con trỏ (hóa đơn 1080, 900)

Kịch bản: `rooms = [300, 450, 450, 700, 900, 1200]`, `extras = [50, 120, 200, 380, 500]`.

```mermaid
flowchart TD
    A[B1: left = 0, right = len(extras) - 1, steps = 0] --> B{B2: left &lt; len(rooms)<br/>và right &gt;= 0?}
    B -- Không --> F[trả (None, steps)]
    B -- Có --> C[B3: steps += 1<br/>total = rooms[left] + extras[right]]
    C --> D{B4: so với invoice}
    D -- total == invoice --> E[trả ((left, right), steps)]
    D -- total &lt; invoice --> G[left += 1]
    D -- total &gt; invoice --> H[right -= 1]
    G --> B
    H --> B
```

**Chạy tay hóa đơn 1080** (kết quả `((3, 3), 5)` → `Hóa đơn 1080: tiền phòng 700 + phụ thu 380, 5 bước`):

| Bước | i (`left`) | j (`right`) | `rooms[i] + extras[j]` | So với hóa đơn | Dịch |
|---:|---:|---:|---:|---|---|
| 1 | 0 | 4 | 300 + 500 = 800 | Nhỏ hơn 1080 | `i = 1` |
| 2 | 1 | 4 | 450 + 500 = 950 | Nhỏ hơn 1080 | `i = 2` |
| 3 | 2 | 4 | 450 + 500 = 950 | Nhỏ hơn 1080 | `i = 3` |
| 4 | 3 | 4 | 700 + 500 = 1200 | Lớn hơn 1080 | `j = 3` |
| 5 | 3 | 3 | 700 + 380 = 1080 | **Bằng** | Trả `((3, 3), 5)` |

**Chạy tay hóa đơn 900** (kết quả `((3, 2), 6)` → `Hóa đơn 900: tiền phòng 700 + phụ thu 200, 6 bước`):

| Bước | i (`left`) | j (`right`) | `rooms[i] + extras[j]` | So với hóa đơn | Dịch |
|---:|---:|---:|---:|---|---|
| 1 | 0 | 4 | 300 + 500 = 800 | Nhỏ hơn 900 | `i = 1` |
| 2 | 1 | 4 | 450 + 500 = 950 | Lớn hơn 900 | `j = 3` |
| 3 | 1 | 3 | 450 + 380 = 830 | Nhỏ hơn 900 | `i = 2` |
| 4 | 2 | 3 | 450 + 380 = 830 | Nhỏ hơn 900 | `i = 3` |
| 5 | 3 | 3 | 700 + 380 = 1080 | Lớn hơn 900 | `j = 2` |
| 6 | 3 | 2 | 700 + 200 = 900 | **Bằng** | Trả `((3, 2), 6)` |

## 4. Vì sao bỏ được một khoản; vì sao `j` phải bắt đầu từ cuối

Hai sổ đều tăng dần, `left` **chỉ tăng**, `right` **chỉ giảm**. Tại thời điểm xét `(i, j)`:

- **Khi `rooms[i] + extras[j] < invoice`:** vì `j` chỉ đi từ cuối xuống nên `extras[j]` là khoản phụ thu **nhỏ nhất trong số còn lại** (`extras[j'] <= extras[j]` với mọi `j' <= j`). Do đó với mọi phụ thu còn lại, `rooms[i] + extras[j'] <= rooms[i] + extras[j] < invoice`: `rooms[i]` không thể ghép được với khoản nào nữa → bỏ được `rooms[i]`, tăng `i`.
- **Khi `rooms[i] + extras[j] > invoice`:** vì `i` chỉ đi từ đầu lên nên `rooms[i]` là khoản tiền phòng **nhỏ nhất còn lại** (`rooms[i'] >= rooms[i]` với mọi `i' >= i`). Do đó `rooms[i'] + extras[j] >= rooms[i] + extras[j] > invoice`: `extras[j]` không thể ghép được với khoản nào nữa → bỏ được `extras[j]`, giảm `j`.
- Mỗi bước loại một khoản nên không bao giờ bỏ sót cặp đúng và dừng sau tối đa `n + m` bước.

**Thử cho cả hai con trỏ cùng đi từ đầu với hóa đơn 1080:** đặt `i = 0, j = 0` rồi tăng cả hai khi tổng nhỏ / lớn:

| Bước | i | j | Tổng | Quyết định sai |
|---:|---:|---:|---:|---|
| 1 | 0 | 0 | 300 + 50 = 350 < 1080 | `i = 1` |
| 2 | 1 | 0 | 450 + 50 = 500 < 1080 | `i = 2` |
| 3 | 2 | 0 | 450 + 50 = 500 < 1080 | `i = 3` |
| 4 | 3 | 0 | 700 + 50 = 750 < 1080 | `i = 4` → **bỏ mất 700**, dù đáp án đúng cần `700 + 380` |
| 5 | 4 | 0 | 900 + 50 = 950 < 1080 | `i = 5` |
| 6 | 5 | 0 | 1200 + 50 = 1250 > 1080 | `j = 1` → 1320, rồi 1420, 1600, 1700: tổng **chỉ tăng thêm**, không bao giờ về lại 1080 |

Kết quả sai `None`, trong khi cặp đúng `(3, 3) = 700 + 380 = 1080` tồn tại. Hỏng ở chỗ: khi tổng **nhỏ hơn** hóa đơn thì phải **tăng khoản phụ thu** (`j` cần xuất phát từ cuối để có chỗ giảm dần), chứ không phải bỏ khoản tiền phòng; nếu cả hai chỉ đi tăng thì tổng chỉ tăng và mọi quyết định bỏ `rooms[i]` đều vô căn cứ. Vì vậy `i` đi từ đầu `rooms` còn `j` **phải đi từ cuối `extras`** để tổng có thể tăng (`i++`) lẫn giảm (`j--`).

## 5. Bảng so sánh

| Tiêu chí | Vét cạn | Hai con trỏ | Bảng băm |
|---|---|---|---|
| Thời gian | `O(n·m)` | `O(n + m)` (≤ `n + m` lần tính tổng) | `O(n + m)` trung bình (`m` lần ghi + tối đa `n` lần tra) |
| Bộ nhớ phụ | `O(1)` | `O(1)` | `O(m)` cho `extra_positions` |
| Điều kiện dữ liệu | Không cần xếp | **Cả hai sổ đã xếp tăng dần** | Không cần xếp |
| Số bước trên kịch bản (`ROOMS` 6, `EXTRAS` 5) | 19, 3, 18, 30, 30 lần kiểm tra cặp (tổng 100) với 1080, 500, 900, 2000, 100 | 5, 3, 6, 6, 5 bước (tổng 25) | 9, 6, 9, 11, 11 lần duyệt phần tử (tổng 46 = 5 phần tử `extras` mỗi hóa đơn + số `rooms` đã quét) |
| Phù hợp 200.000 khoản | Không (`4×10¹⁰` cặp) | Rất phù hợp: ~0,13 giây, `O(1)` bộ nhớ | Phù hợp: ~0,26 giây, tốn thêm `O(m)` bộ nhớ |

**Lựa chọn và lý do:**
- **Hai sổ đã xếp sẵn (bối cảnh bài):** dùng **hai con trỏ** — `O(n + m)` thời gian, `O(1)` bộ nhớ phụ, không cần xây từ điển 200.000 phần tử cho mỗi hóa đơn, và đếm được số bước để báo cáo (`match_line`).
- **Sổ chưa xếp:** dùng **bảng băm** — vẫn `O(n + m)` mà không tốn `O(n log n + m log m)` để xếp; đúng cả khi thứ tự hai sổ bất kỳ (test `match_hash([900, 300, 700], [500, 50, 380], 1080) == (2, 2)`). Hai con trỏ trên dữ liệu chưa xếp cho kết quả sai.
- **Vẫn giữ vét cạn** làm bản đối chiếu trên dữ liệu nhỏ: dễ chứng minh đúng nhất (xét đủ mọi cặp), dùng để sinh 500 bộ ngẫu nhiên kiểm tra chéo `(brute is None) == (two_pointers is None) == (hash is None)` và tính hợp lệ cặp trả về.

## 6. Bộ dữ liệu thử

Ký hiệu `ROOMS = [300, 450, 450, 700, 900, 1200]`, `EXTRAS = [50, 120, 200, 380, 500]`.

| # | Đầu vào (phủ bẫy) | Mong đợi (tính tay) | Vét cạn | Hai con trỏ | Bảng băm |
|---|---|---|---|---|---|
| 1 | `ROOMS`, `EXTRAS`, `1080` (kịch bản) | Khớp `700 + 380`, 5 bước | `(3, 3)` | `((3, 3), 5)` | `(3, 3)` |
| 2 | `ROOMS`, `EXTRAS`, `900` (kịch bản) | Khớp `700 + 200`, 6 bước | `(3, 2)` | `((3, 2), 6)` | `(3, 2)` |
| 3 | `[]`, `EXTRAS`, `500`; `ROOMS`, `[]`, `500` (Bẫy 1: một sổ rỗng) | Không khớp, 0 bước | `None`; `None` | `(None, 0)`; `(None, 0)` | `None`; `None` |
| 4 | `[100]`, `[1, 2, ..., 9]`, `105` (Bẫy 1: dài khác nhau) | Khớp `100 + 5`, 5 bước (giảm `j` từ 8 về 4) | `(0, 4)` | `((0, 4), 5)` | `(0, 4)` |
| 5 | `[400]`, `[400]`, `800`; `[400, 400]`, `[100]`, `800` (Bẫy 2) | Khớp `(0, 0)`, 1 bước; không khớp, 2 bước | `(0, 0)`; `None` | `((0, 0), 1)`; `(None, 2)` | `(0, 0)`; `None` |
| 6 | `ROOMS`, `EXTRAS`, `2000`; `ROOMS`, `EXTRAS`, `100` (Bẫy 3: tổng nhỏ/lớn hơn mọi cặp) | Không khớp, 6 bước; không khớp, 5 bước | `None`; `None` | `(None, 6)`; `(None, 5)` | `None`; `None` |
| 7 | `[100]`, `[400, 500, 500]`, `600` (Bẫy 4: nhiều cặp đúng) | Đều khớp; hai con trỏ lấy `j = 2` trước → cặp khác vẫn hợp lệ | `(0, 1)` | `((0, 2), 1)` | `(0, 1)` |
| 8 | `[900, 300, 700]`, `[500, 50, 380]`, `1080` (Bảng băm không cần xếp) | Bảng băm khớp `700 + 380`; hai con trỏ **không dùng được** khi chưa xếp | `(2, 2)` | `(None, 4)` (vô nghĩa, sổ chưa xếp) | `(2, 2)` |
| 9 | `a = [0, 2, ..., 399998]`, `b = [1, 3, ..., 399999]` (200.000 mỗi sổ), `invoice = 10`; `invoice = 799997` (Bẫy 5) | `10`: không khớp, `200005` bước; `799997`: `(199999, 199999)`, `200000` bước; đều < 2 giây | Không chạy (`4×10¹⁰` cặp) | `(None, 200005)` (~130 ms); `((199999, 199999), 200000)` (~81 ms) | `None` (~266 ms); `(199999, 199999)` (~260 ms) |

Chạy `python doi_soat_hai_so.py` in đúng 7 dòng của kịch bản trong README; `python -m pytest -q test_doi_soat_hai_so.py` xanh cả 7 test (thời gian đo trên Python 3.14.11, Windows).
