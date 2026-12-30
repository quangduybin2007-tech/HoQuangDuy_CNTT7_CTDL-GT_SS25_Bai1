# Phân tích và thiết kế: phiếu phản biện tự động

> Tài liệu tham khảo có hỗ trợ AI. Đề quy định AI-0; người học cần tự triển khai, kiểm chứng và trình bày bài nộp.

## 1. Input / Output

Yêu cầu của hàm đang phản biện: nhận sales (list[int], chưa xếp) và k (int không âm), trả list số lượng bán cao nhất giảm dần, độ dài min(k, len(sales)), tuyệt đối không làm đổi sales của người gọi.

TABLE là list các bộ ((sales, k), expected) với expected là list[int]. cases là list các cặp (sales, k). func là hàm đang phản biện, brute là hàm đối chứng được giả định đúng. Mỗi lời gọi nhận bản sao list(sales) riêng, vì dữ liệu trong bài chỉ chứa số nguyên bất biến, không cần sao chép sâu.

| Hàm | Đầu vào (kiểu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `table_step(func, table)` | Hàm callable, list các dòng test | list[int] số thứ tự dòng không đạt (từ 1) | Hàm trả sai hoặc phát sinh Exception: ghi dòng thất bại rồi tiếp tục; bảng rỗng: []; bản A sửa bản sao, không làm đổi TABLE |
| `compare_step(func, brute, cases)` | Hai callable, list các cặp (list[int], int) | int số bộ sai kết quả | Func phát sinh Exception vẫn tính sai một bộ; 0 bộ trả 0; mỗi lời gọi func và brute nhận hai bản sao độc lập |
| `side_effect_step(func, table)` | Callable, list dòng test | list[int] các dòng mà list sau gọi khác list ban đầu | Hàm sửa rồi báo lỗi vẫn ghi nhận; hàm lỗi nhưng không sửa thì không ghi tác dụng phụ; rỗng trả [] |
| `decide(failed_rows, wrong, total, changed_rows)` | list[int], int, int, list[int] | str: giữ / sửa / loại bỏ | Cả ba sạch: giữ; sai 100/200: sửa, 101/200: loại bỏ; total=0 và không có lỗi khác: giữ; chỉ tác dụng phụ: sửa |
| `review(name, func, brute, table, cases)` | Tên str, hai callable, bảng và bộ đối chiếu | list[str] đúng 5 dòng: tên, B2, B3, tác dụng phụ, quyết định | Có thể trả phiếu cho hàm lỗi, sai hoặc thay đổi dữ liệu; nếu bảng/cases rỗng vẫn định dạng 0/0 và quyết định đúng; không sửa dữ liệu thử |

Quy ước: xử lý Exception thông thường phát sinh từ func, không nuốt tín hiệu dừng chương trình như KeyboardInterrupt hoặc SystemExit. Nếu brute phát sinh lỗi thì lỗi được truyền ra vì không thể coi bản đối chứng hỏng là bằng chứng hàm đang phản biện sai.

## 2. Bước 1: đọc hiểu bốn bản AI

### Yêu cầu cần đọc trước

- Kết quả phải có thứ tự giảm dần.
- k = 0 → [].
- k lớn hơn n → trả tất cả n số.
- Không thay đổi sales.
- Các số trùng vẫn được giữ nếu nằm trong top k.

### Giải thích từng dòng, dự đoán và đối chiếu với phiếu

| Bản | Từng dòng làm gì | Dự đoán từ đọc mã trước khi kiểm tra | Kết quả phiếu thực tế |
|---|---|---|---|
| A | sales.sort(reverse=True): xếp giảm dần tại chỗ. return sales[:k]: lấy k phần tử đầu, trả list mới; k vượt n vẫn an toàn, k=0 trả rỗng. | B2 và B3 sẽ đúng kết quả, nhưng kiểm tra tác dụng phụ phát hiện sort sửa sales; B5 phải sửa. | B2 6/6, B3 sai 0/200; thay đổi ở dòng 4,5,6; sửa. |
| B | rest = list(sales): chép sales. result = []: tạo list kết quả. for _ in range(k): lặp k lần. best = max(rest): lấy số lớn nhất còn lại. result.append(best): thêm số đó vào cuối kết quả. rest.remove(best): xóa lần xuất hiện đầu tiên của best khỏi bản sao, không xóa khỏi sales. return result: trả list giảm dần. | B2 và B3 gặp lỗi khi k > n vì max([]) phát sinh ValueError. Không có tác dụng phụ với sales. B4 cũng có chi phí ẩn: max và remove đều có thể duyệt tuyến tính mỗi lượt. | B2 5/6, không đạt dòng 5; sai 54/200; không sửa sales; sửa. |
| C | return sorted(sales)[-k:]: sorted tạo list mới theo thứ tự tăng, lát cắt lấy k phần tử cuối khi k > 0; trả theo thứ tự tăng thay vì giảm; k=0 cho toàn bộ list. | B2 và B3 có thể sai thứ tự và k=0; không có tác dụng phụ. Dòng 3 giá bằng nhau che giấu sai thứ tự; dòng 1 list rỗng che lỗi -0. | B2 3/6, không đạt dòng 4,5,6; sai 128/200; không sửa sales; loại bỏ. |
| D | return sorted(sales, reverse=True)[:k]: tạo list mới giảm dần, lấy lát cắt từ đầu tới k, k vượt n lấy hết, k=0 lấy rỗng. | B2 và B3 đạt, không có tác dụng phụ; giữ nếu kết quả sạch. | B2 6/6, sai 0/200, không sửa sales; giữ. |

### Bảng kết quả theo từng dòng TABLE

Các giá trị dưới đây thu được từ lời gọi trên bản sao; lỗi của B tính là không đạt.

| Dòng | (sales, k) | Mong đợi | A | B | C | D |
|---:|---|---|---|---|---|---|
| 1 | ([],0) | [] | [] | [] | [] | [] |
| 2 | ([7],1) | [7] | [7] | [7] | [7] | [7] |
| 3 | ([5,5,5],2) | [5,5] | [5,5] | [5,5] | [5,5] | [5,5] |
| 4 | ([3,9,4],2) | [9,4] | [9,4] | [9,4] | [4,9] | [9,4] |
| 5 | ([3,9],5) | [9,3] | [9,3] | ValueError | [3,9] | [9,3] |
| 6 | ([3,9],0) | [] | [] | [] | [3,9] | [] |

Bản A chỉ thay đổi list ở dòng 4, 5, 6 vì các list ở dòng 1–3 rỗng, một phần tử hoặc mọi giá trị bằng nhau, nên xếp lại không làm thay đổi nội dung quan sát được.

### Bước 4: độ phức tạp và chi phí ẩn

Gọi n=len(sales), t=min(k,n), k>=0. Tính thời gian xấu nhất trên miền dữ liệu hợp lệ mà hàm có thể trả kết quả.

| Bản | Thời gian | Bộ nhớ phụ và chi phí ẩn |
|---|---|---|
| A | O(n log n + t) | sort làm việc tại chỗ nhưng Timsort có thể dùng O(n) bộ nhớ làm việc; lát cắt O(t). Tác dụng phụ làm đổi list nguồn, kể cả k=0. |
| B | O(n + nk) khi 0<=k<=n, chậm nhất O(n²) | O(n) cho rest và result. max duyệt rest, remove cũng tìm tuyến tính và dịch phần tử. Nếu k>n, hàm chạy n lượt rồi lỗi. |
| C | O(n log n + t) với k>0; k=0 lát cắt toàn bộ list | O(n) cho list sorted và lát cắt; sai quy tắc kết quả dù không làm đổi sales. |
| D | O(n log n + t) | O(n) cho sorted và lát cắt. Đúng và không đổi nguồn, nhưng vẫn xếp toàn bộ nếu k nhỏ; chi phí này có thể tối ưu sau nếu có yêu cầu hiệu năng riêng. |

B4 ở đây là phân tích thuật toán, không phải tiêu chí độc lập của hàm decide vì đề quy định quyết định chỉ dựa vào B2, B3 và tác dụng phụ. Phiếu tự động cũng không thực hiện B1 đọc mã bằng ngôn ngữ tự nhiên hoặc B4 đo hiệu năng; các bước đó được phân tích trong tài liệu.

## 3. Bản C: dòng 3 của bảng và lát cắt [-0:]

Dòng 3 có sales=[5,5,5], k=2. sorted(sales) trả [5,5,5]. Lát cắt [-2:] trả [5,5]; mọi phần tử bằng nhau nên tăng dần và giảm dần không khác. Test này đạt dù thuật toán sai thứ tự ở các dữ liệu có giá trị khác nhau.

Trong Python, -0 bằng 0. Do đó sorted(sales)[-0:] hoàn toàn tương đương sorted(sales)[0:], lấy toàn bộ danh sách từ vị trí 0 tới hết.

Ví dụ sales=[3,9], k=0:

```python
sorted([3, 9])[-0:]
# Kết quả [3, 9], không phải []
```

Khi sales=[], cả toàn bộ list và kết quả đúng đều là [], vì vậy dòng 1 không làm lộ lỗi k=0. Dòng 6 mới bắt được lỗi.

Đây là lý do một vài test xanh chưa chứng minh mã đúng trên mọi trường hợp.

## 4. Giải thuật side_effect_step và lưu đồ

### Ý tưởng

Cần kiểm tra riêng nội dung list đầu vào sau khi hàm chạy, không đánh giá tác dụng phụ chỉ dựa vào kết quả trả về. Tạo argument = list(sales), giữ sales gốc làm mốc. Hàm có thể sửa argument mà không làm hỏng TABLE.

### Các bước

- B1: Khởi tạo changed_rows = [].
- B2: Duyệt từng dòng ((sales, k), expected) bằng enumerate(table, 1). Không sử dụng expected trong bước này.
- B3: Tạo bản sao argument = list(sales) trước khi gọi.
- B4: Gọi func(argument, k) trong try; nếu có Exception, bắt lỗi để không dừng vòng lặp. Không đưa phép so sánh vào trong try vì hàm có thể phát sinh lỗi sau khi sửa.
- B5: Sau lời gọi (dù thành công hay lỗi), nếu argument != sales, thêm số thứ tự dòng vào changed_rows.
- B6: Quay lại dòng kế tiếp; hết bảng trả changed_rows.

Không dùng module copy. Phép so sánh list kiểm tra độ dài, thứ tự và giá trị phần tử sau lời gọi. Với dữ liệu list[int], bản sao nông là đủ. Với kiểu lồng nhau, cách này chưa đảm bảo cô lập; bài không có list lồng trong sales. Kiểm tra trước/sau cũng không phát hiện được việc hàm tạm sửa rồi phục hồi y hệt hoặc tác dụng phụ ngoài danh sách; phạm vi đề chỉ kiểm tra trạng thái cuối của list truyền vào.

### Lưu đồ

```mermaid
flowchart TD
    A([Bắt đầu]) --> B["changed_rows = []"]
    B --> C{"Còn dòng test?"}
    C -- Không --> D["Trả changed_rows"]
    C -- Có --> E["argument = list(sales)"]
    E --> F["Gọi func(argument, k)"]
    F --> G{"Có Exception?"}
    G -- Có --> H["Bắt lỗi và tiếp tục"]
    G -- Không --> I{"argument != sales?"}
    H --> I
    I -- Có --> J["Thêm số thứ tự dòng"]
    J --> C
    I -- Không --> C
    D --> K([Kết thúc])
```

### Ví dụ tác dụng phụ trước khi báo lỗi

Với func thực hiện sales.pop() rồi raise ValueError, dòng (([1],1),[1]) nhận argument=[1], sau pop là [], khác sales gốc [1]. Dù báo lỗi, vẫn ghi dòng 1. Dòng (([],0),[]) gọi pop trên list rỗng báo IndexError nhưng list giữ nguyên, không ghi. Kết quả chạy thực tế: [1].

### Độ phức tạp của công cụ

Với N dòng test, mỗi list dài tối đa n, chi phí tạo bản sao và so list lần lượt O(n); chi phí hàm phản biện còn tùy thuật toán. table_step và side_effect_step mất O(N*(n + T(n,k))) thời gian, trong đó T là chi phí func. compare_step còn cộng chi phí bản đối chứng trên mỗi bộ. Bộ nhớ phụ cho bản sao tại một lượt O(n), danh sách dòng lỗi tối đa O(N), ngoài bộ nhớ do func sử dụng.

## 5. Nhật ký giữ – sửa – loại bỏ

| Bản | Phần mã | Quyết định | Bằng chứng | Dòng sửa đề xuất |
|---|---|---|---|---|
| A | sales.sort(reverse=True); return sales[:k] | sửa | 6/6, sai 0/200 nhưng thay đổi dòng 4,5,6 | Thay cả hai dòng bằng return sorted(sales, reverse=True)[:k] để xếp trên list mới. |
| B | for _ in range(k); best = max(rest) | sửa | Không đạt dòng 5, sai 54/200, không tác dụng phụ | Thay for _ in range(k): bằng for _ in range(min(k, len(rest))): để không gọi max trên list rỗng. |
| C | return sorted(sales)[-k:] | loại bỏ | Không đạt dòng 4,5,6, sai 128/200 > 100; không tác dụng phụ | Không giữ bản C theo quy tắc phiếu. Thay bằng bản D nếu cần triển khai chức năng. |
| D | return sorted(sales, reverse=True)[:k] | giữ | 6/6, sai 0/200, không tác dụng phụ | Không sửa. |

Các đề xuất A và B chỉ là bản sửa minh họa trong tài liệu; bốn hàm AI gốc không được thay đổi trong phieu_phan_bien.py. Khi chạy riêng hai bản sửa đề xuất trên TABLE và make_cases(23,200), mỗi bản đều trả failed_rows=[], wrong=0, changed_rows=[], xác nhận sửa được lỗi đã phát hiện. B vẫn có độ phức tạp lớn khi k gần n.

### Quy tắc quyết định

- Ba kiểm tra sạch → giữ.
- Nếu wrong*2 > total → loại bỏ (dùng phép nhân để không cần chia).
- Còn lại → sửa.

Đã kiểm tra trực tiếp: sai 100/200 trả sửa; 101/200 trả loại bỏ; bảng rỗng, 0 bộ và không tác dụng phụ trả giữ.

## 6. Kiểm chứng thực tế

Chạy python phieu_phan_bien.py, kết quả khớp kịch bản:

```text
ai_best_a
  B2 test biên: 6/6 dòng đạt
  B3 đối chiếu: sai 0/200 bộ
  tác dụng phụ: sửa dữ liệu ở dòng 4, 5, 6
  quyết định: sửa
ai_best_b
  B2 test biên: 5/6 dòng đạt, không đạt: dòng 5
  B3 đối chiếu: sai 54/200 bộ
  tác dụng phụ: không
  quyết định: sửa
ai_best_c
  B2 test biên: 3/6 dòng đạt, không đạt: dòng 4, 5, 6
  B3 đối chiếu: sai 128/200 bộ
  tác dụng phụ: không
  quyết định: loại bỏ
ai_best_d
  B2 test biên: 6/6 dòng đạt
  B3 đối chiếu: sai 0/200 bộ
  tác dụng phụ: không
  quyết định: giữ
```

Chạy python -m pytest -q trên test_phieu_phan_bien.py nguyên gốc: 6 passed, 1 warning in 0.04s. Cảnh báo deprecated API xuất phát từ plugin anyio của môi trường pytest, không phải lỗi bài làm.

Sau khi chạy phiếu cho cả bốn bản AI, so TABLE và cases với bản ghi ban đầu: hai bộ dữ liệu giữ nguyên. Bản đối chứng dùng cùng biểu thức sorted với bản D nên không phải kiểm chứng độc lập về cách cài đặt; giữ đúng bản đối chứng đề cung cấp. Test biên có expected tính tay vẫn giúp kiểm chứng các quy tắc và phát hiện tác dụng phụ riêng.
