# Thực hành chạy từng cell cho một ngân hàng (ví dụ ABB)

---

## Mục lục
1. [Chuẩn bị và bản đồ cell](#1-chuẩn-bị-và-bản-đồ-cell)
2. [Cell #1: Cài đặt Colab](#2-cell-1-cài-đặt-colab)
3. [Cell #4: Cấu hình, đổi `BANKS = ['ABB']`](#3-cell-4-cấu-hình-đổi-banks--abb)
4. [Cell #5: Lab 1, kiểm kê](#4-cell-5-lab-1-kiểm-kê)
5. [Cell #6–#8: Lab 2, lấy chữ và OCR](#5-cell-68-lab-2-lấy-chữ-và-ocr)
6. [Cell #9: Lab 3, làm sạch](#6-cell-9-lab-3-làm-sạch-và-tách-câu)
7. [Cell #13: Lab 4a, từ điển seed và Matcher](#7-cell-13-lab-4a-từ-điển-seed-và-matcher)
8. [Cell #14: Lab 4b, tìm ứng viên](#8-cell-14-lab-4b-tìm-ứng-viên-từ-khóa)
9. [Cell #15–#16: Lab 5, gán nhãn](#9-cell-1516-lab-5-gán-nhãn-và-dựng-từ-điển)
10. [Cell #17–#18: Lab 6.1, tính chỉ số](#10-cell-1718-lab-61-tính-chỉ-số-dt)
11. [Cell #21: Lab 6.3, vẽ biểu đồ](#11-cell-21-lab-63-vẽ-diễn-biến-theo-nhóm)
12. [Cell #22–#25: Lab 7, kiểm định](#12-cell-2225-lab-7-kiểm-định)
13. [Cell #26: Lab 8, panel](#13-cell-26-lab-8-bảng-panel)
14. [Cell #27–#32: Bảng kiểm tra và số liệu](#14-cell-2732-bảng-kiểm-tra-và-số-liệu)
15. [Dữ liệu ABB thật, theo từng năm](#15-dữ-liệu-abb-thật-theo-từng-năm)
16. [Cách "mở" từng file để nhìn dữ liệu](#16-cách-mở-từng-file-để-nhìn-dữ-liệu)
17. [Bài tập tự kiểm tra](#17-bài-tập-tự-kiểm-tra-có-đáp-án)
18. [Lỗi thường gặp](#18-lỗi-thường-gặp-và-cách-xử-lý)
19. [Ba lộ trình thực hành](#19-ba-lộ-trình-thực-hành)
20. [Từ 1 ngân hàng lên 27 ngân hàng](#20-từ-1-ngân-hàng-lên-27-ngân-hàng)

---

## 1. Chuẩn bị và bản đồ cell

### 1.1. Chuẩn bị dữ liệu trên Google Drive

```
MyDrive/mit/KLTN/Data/BCTN/
└── ABB/
    ├── ABB_BCTN_2016.pdf
    ├── ABB_BCTN_2017.pdf
    ├── ...
    └── ABB_BCTN_2025.pdf        ← 10 file (2016–2025)
```

- Tên file phải đúng mẫu `<MÃ>_BCTN_<NĂM>.pdf` (hoặc `<MÃ>_<NĂM>.pdf`).
- Nếu đường dẫn Drive của bạn khác thì sửa `BASE` ở cell #4.
- Các thư mục `_data/...` và `_pooled/...` do notebook **tự tạo**, bạn không cần tạo tay.

### 1.2. Bản đồ cell

Mình đánh số các cell **code** từ #1 đến #36 theo thứ tự trong notebook (không tính cell văn bản).

| Cell | Nội dung | Có cần chạy cho ABB? | Ghi chú |
|---|---|---|---|
| #1 | Cài đặt Colab (pip, tessdata, mount Drive) | **Có** | Chỉ trên Colab |
| #2, #3 | Lệnh `!mkdir`, `!find ... cp` | Không | Đã comment; Lab 1 tự chép PDF |
| #4 | Cấu hình và hàm dùng chung | **Có**, nhớ **sửa `BANKS`** | Không in gì |
| #5 | Lab 1: kiểm kê | **Có** | In G1 |
| #6 | Lab 2: định nghĩa hàm OCR | **Có** | Chỉ định nghĩa hàm |
| #7 | Lab 2: **chạy** OCR | **Có**, phải **bỏ `#`** | Bước chậm nhất |
| #8 | Dọn QC ngoài 2016–2025 | Có (an toàn) | Không in gì |
| #9 | Lab 3: làm sạch, tách câu | **Có** | In G3 |
| #10, #11, #12 | Các lệnh xem chi tiết (comment) | Tùy chọn | Bỏ `#` khi cần |
| #13 | Lab 4a: seed và Matcher | **Có** | In số từ khóa seed |
| #14 | Lab 4b: tìm ứng viên | **Có** | Tạo `candidates.csv` |
| #15 | Định nghĩa `lab5_build_dict` | Có | Chỉ định nghĩa |
| #16 | Chạy `lab5_build_dict()` | **Có, sau khi gán nhãn tay** | In G4 |
| #17 | Lab 6.1: tính chỉ số | **Có** | Tạo `dt_index.csv`, `hits.csv` |
| #18 | Kiểm tra số ngân hàng, trùng, năm | Có | Với ABB ra `1 ['ABB']` |
| #19 | Dọn mẫu ngoài 2016–2025 (comment) | Không | |
| #20 | Lab 6.2 Word2Vec | **Bỏ qua** | Corpus quá nhỏ |
| #21 | Lab 6.3: vẽ biểu đồ theo nhóm | Có | |
| #22 | Lab 7: định nghĩa hàm kiểm định | **Có** | Định nghĩa `REV`, `eval_*`, `robustness` |
| #23 | Tạo 2 file mẫu precision và recall | **Có** | **Bước tay tiếp theo** |
| #24 | Kiểm tra trùng | Có | In bảng rỗng là tốt |
| #25 | `eval_precision` và `eval_recall` và `robustness` | **Có, sau khi gán nhãn tay** | |
| #26 | Lab 8: panel | **Có** | Tạo `dt_panel.csv` |
| #27 | Bảng kiểm tra `pipeline_status` | Có | |
| #28–#32 | Cell "Số liệu" | Có | Có dòng ghi chú "phải ra 27" |
| #33–#36 | Cell trống | Không | |

### 1.3. Thời gian: cái gì chậm, cái gì nhanh

- **Chậm nhất là OCR (cell #7).** Code ước tính khoảng **25 giây mỗi trang mỗi luồng**; Colab thường có 2 luồng. Báo cáo ABB nào ít trang `scan`/`garbled` thì OCR rất ít.
- Các bước còn lại (làm sạch, đếm...) thường nhanh hơn OCR rất nhiều.
- Muốn biết trước phải OCR bao nhiêu trang: chạy `lab2_plan` (mục 5.2).

---

## 2. Cell #1: Cài đặt Colab

**Mục đích:** cài thư viện, tải mô hình OCR tiếng Việt, gắn Google Drive.

**Chạy:** chạy nguyên cell. Chỉ chạy **một lần** mỗi khi mở phiên Colab mới.

**Kỳ vọng thấy (output thật trong notebook):**

```
tessdata: {'vie.traineddata': '12.4 MB', 'eng.traineddata': '15.4 MB'}
Drive already mounted at /content/drive; to attempt to forcibly remount, ...
```

**Đọc kết quả:**
- Hai dòng `*.traineddata` cho biết mô hình OCR đã tải xong. Kích thước đúng khoảng 12 MB (`vie`) và 15 MB (`eng`). Nhỏ hơn 1 MB nghĩa là tải dở, code tự tải lại.
- Lần đầu bạn sẽ thấy hộp thoại xin quyền truy cập Google Drive. Bấm cho phép.

**Hai dòng quan trọng trong cell (đừng xóa):**
- `OMP_THREAD_LIMIT = '1'`: tránh Tesseract tranh luồng, nếu thiếu thì OCR chậm gấp nhiều lần và nhìn như "treo".
- `TESS_MODEL = 'tessdata_best'`: chính xác nhưng chậm khoảng 3 lần. Nếu quá chậm, đổi thành `'tessdata_fast'`.

**Lỗi thường gặp:** không mount được Drive thì chạy lại cell và chọn đúng tài khoản; hoặc dùng `drive.mount('/content/drive', force_remount=True)`.

---

## 3. Cell #4: Cấu hình, đổi `BANKS = ['ABB']`

**Mục đích:** nạp thư viện, định nghĩa cấu hình và các hàm dùng chung (`clean_tokens`, `split_glued`, `gate`...).

**Việc DUY NHẤT bạn phải sửa trước khi chạy:**

```python
# Mặc định (27 ngân hàng):
BANKS = ['ABB','ACB','BAB','BID','BVB','CTG','EIB','HDB','KLB','LPB','MBB','MSB','NAB','NVB','OCB','PGB','SGB','SHB','SSB','STB','TCB','TPB','VAB','VBB','VCB','VIB','VPB']

# Đổi thành (chỉ để thực hành):
BANKS = ['ABB']
```

Nếu đường dẫn Drive của bạn khác, sửa luôn dòng `BASE = Path('...')`.

**Kỳ vọng thấy:** không in gì. Cell này chỉ định nghĩa biến và hàm. Không báo lỗi là xong.

**Kiểm tra nhanh** (thêm một cell trống, chạy thử):

```python
print(BANKS, BASE.exists())      # ['ABB'] True
print(clean_tokens('Ứng dụng AI để xác thực e-KYC, lợi nhuận đạt 12.500 tỷ đồng'))
```

**Kết quả đã chạy thử bằng chính code của notebook:**

```
['ứng', 'dụng', 'trí', 'tuệ', 'nhân', 'tạo', 'để', 'xác', 'thực', 'ekyc', 'lợi', 'nhuận', 'đạt', '#', 'tỷ', 'đồng']
```

Quan sát: `AI` thành `trí tuệ nhân tạo` (4 âm tiết), `e-KYC` thành `ekyc`, `12.500` thành `#`, và **không bỏ stopword** (`để`, `đạt` vẫn còn).

**Lỗi thường gặp:** quên sửa `BANKS` thì Lab 1 chạy cho cả 27 ngân hàng và báo thiếu thư mục. Đặt `print(BANKS)` ngay sau để chắc chắn.

---

## 4. Cell #5: Lab 1, kiểm kê

**Mục đích:** chắc chắn đủ 10 báo cáo ABB (2016–2025), tên đúng mẫu, mở được. Tạo `inventory.csv`.

**Chạy:** chạy nguyên cell.

**Kỳ vọng thấy (output thật cho ABB, dòng đầu của cell):**

```
✅ G1 Kiểm kê - 10 file | thiếu năm: không | trùng: không | không mở được: không | tên sai mẫu: không
```

Sau đó cell hiển thị `inv.head()` (5 dòng đầu của bảng kiểm kê), với các cột:

| doc | bank | year | file | pages |
|---|---|---|---|---|
| ABB_2016 | ABB | 2016 | `.../ABB/_data/raw_pdf/ABB_BCTN_2016.pdf` | `<số trang>` |
| ABB_2017 | ABB | 2017 | ... | `<số trang>` |

*(Output đang lưu trong notebook hiển thị 5 dòng của VPB vì VPB là ngân hàng cuối trong vòng lặp. Khi bạn chạy với `BANKS = ['ABB']` sẽ thấy các dòng của ABB.)*

**Đọc kết quả:**
- `pages = -1` nghĩa là PDF không mở được (file hỏng).
- File nào không đúng mẫu tên nằm trong "tên sai mẫu" và **không** vào bảng.
- File có năm ngoài 2016–2025 bị bỏ qua (`continue`), nên không thấy trong bảng.

**Đã tạo ra file:** `ABB/_data/inventory.csv` và bản chép PDF ở `ABB/_data/raw_pdf/`.

**Lỗi thường gặp:**

| Lỗi | Nguyên nhân | Cách xử lý |
|---|---|---|
| `thiếu năm: [2017]` | Thiếu file PDF năm 2017 | Bổ sung file, hoặc nếu thực sự không có thì khai báo trong khóa luận (như PGB 2017, VBB 2016) |
| `tên sai mẫu: ['ABB_2023_final.pdf']` | Tên không đúng mẫu | Đổi thành `ABB_BCTN_2023.pdf` |
| `FileNotFoundError` | Sai đường dẫn `BASE` hoặc Drive chưa mount | Kiểm tra cell #1 và #4 |

---

## 5. Cell #6–#8: Lab 2, lấy chữ và OCR

Ba cell này đi cùng nhau.

### 5.1. Cell #6: định nghĩa hàm

Chạy nguyên cell. Chỉ định nghĩa hàm (`page_quality`, `lab2_plan`, `lab2_extract`...). Cuối cell có hai dòng comment `PLAN = ...` bạn sẽ dùng ở bước kế tiếp.

**Chạy thử `page_quality` trên một đoạn chữ** (thêm cell trống):

```python
print(page_quality('Ngân hàng đẩy mạnh chuyển đổi số và các dịch vụ thanh toán trực tuyến cho khách hàng.'))
print(page_quality('   '))
print(page_quality('1 2 3 4 5 6 7 8'))
```

Kết quả đã chạy thử bằng chính hàm của notebook:

| Đầu vào | Kết quả |
|---|---|
| Câu tiếng Việt như trên | `('ok_vi', 0.269)` |
| Chuỗi chỉ có khoảng trắng | `('scan', 0.0)` |
| `'1 2 3 4 5 6 7 8'` (dưới 20 ký tự) | `('scan', 0.0)` |
| Chuỗi toàn số nhưng dài hơn 20 ký tự | `('ok_num', 0.0)` |

### 5.2. Bước 1: xem khối lượng OCR (vài giây)

Bỏ dấu `#` ở hai dòng trong cell #6 (hoặc chạy trong cell mới):

```python
PLAN = pd.concat([lab2_plan(b) for b in BANKS], ignore_index=True)
display(PLAN)
```

**Định dạng output** (ví dụ thật của BID, vì output lưu trong notebook là của BID):

```
Tổng 24 trang cần OCR (~5 phút nếu ~25 giây/trang/luồng; số thật xem ở dòng tiến độ).
```

| doc | pages | ok | scan | garbled | can_OCR | ocr_phut_uoc_tinh | done |
|---|---|---|---|---|---|---|---|
| BID_2016 | 154 | 143 | 10 | 1 | 11 | 2,3 | True |
| BID_2017 | 144 | 141 | 2 | 1 | 3 | 0,6 | True |
| BID_2018 | 149 | 149 | 0 | 0 | 0 | 0,0 | True |

**Cách đọc các cột:**

| Cột | Nghĩa |
|---|---|
| `pages` | Tổng số trang |
| `ok` | Trang chữ tốt (gồm `ok_vi`, `ok_en`, `ok_num`) |
| `scan` | Trang gần như không có chữ |
| `garbled` | Trang chữ hỏng |
| `can_OCR` | Số trang thực sự cần OCR (`garbled` + `scan` có ảnh; trang `scan` không có ảnh là trang trắng, bỏ qua) |
| `ocr_phut_uoc_tinh` | Thời gian ước tính (phút) |
| `done` | Báo cáo đã có file `.txt` chưa (True: đã xong, sẽ được bỏ qua) |

Của ABB bạn sẽ thấy các dòng `ABB_2016` ... `ABB_2025` với số của riêng nó.

### 5.3. Cell #7: chạy thật (phải bỏ `#`)

Cell này **toàn bộ là comment**. Gợi ý chạy theo ba mức.

**Mức 1: thử một báo cáo khó** (khuyến nghị làm đầu tiên). Notebook gợi ý đúng ABB_2023: đây là ca hỏng nặng của bản cũ.

```python
lab2_extract('ABB', only=['ABB_2023'], max_minutes=20)
```

**Mức 2: chạy cả ABB và kiểm tra G2:**

```python
for b in BANKS:
    lab2_extract(b, max_minutes=None)
    g = doc_qc_extract(b); check_extract(b, g)
g
```

**Mức 3: OCR lại một báo cáo còn hỏng với độ phân giải cao hơn:**

```python
lab2_extract('ABB', only=['ABB_2023'], dpi=400, force=True)
```

**Kỳ vọng thấy khi OCR đang chạy** (định dạng suy ra từ code, `<...>` là số bạn sẽ thấy):

```
[ABB_2023] <n> trang | đã xong <k> | cần OCR <m> (dpi=250, lang=vie, workers=2)
   OCR trang  <p> [1/<m>]  <s>s -> ok_vi    ocr  | còn ~<x> phút
   OCR trang  <p> [2/<m>]  <s>s -> ok_vi    ocr  | còn ~<x> phút
   ...
[ABB_2023] ✔ xong sau <t> phút
```

**Đọc từng dòng:**
- `đã xong <k>`: số trang đã có sẵn trong checkpoint (text tốt, trang trắng, hoặc OCR xong ở lần chạy trước).
- `cần OCR <m>`: số trang còn phải OCR trong lần chạy này.
- `-> ok_vi ocr`: sau OCR trang đó đạt nhãn tốt (`method = ocr`).
- `-> blank ocr`: OCR cũng ra rỗng, vậy đó là trang hình, chấp nhận.
- `-> garbled ocr_still_bad`: OCR rồi mà vẫn hỏng. Đếm vào "trang hỏng" của G2.
- `-> garbled ocr_error ⚠ ...`: lỗi kỹ thuật; thường do thiếu `vie.traineddata`.

**Máy đứt kết nối hoặc hết `max_minutes`?** Chạy lại đúng cell. Mỗi trang xong đã lưu vào `qc/cache/ABB_2023.jsonl`, nên chương trình làm tiếp từ trang dở.

**Kỳ vọng thấy ở G2** (định dạng, ví dụ thật của BID):

```
✅ G2 Trích text - 10 báo cáo, 20 trang được OCR tự động | còn trang hỏng: không
```

kèm bảng:

| doc | pages | ocr_pages | bad_pages | vn_ratio | bad_share | extract_ok |
|---|---|---|---|---|---|---|
| BID_2016 | 154 | 10 | 1 | 0,2646 | 0,006 | True |

Cách đọc: `bad_share` = `bad_pages / pages`. BID_2016 chỉ 0,6% trang hỏng nên đạt (ngưỡng 5%).

**Đã tạo ra file** (trong `ABB/_data/`):
- `text/ABB_2023.txt`: toàn bộ text, các trang cách nhau bởi ký tự ngắt trang `\f`.
- `qc/pages_qc.csv`: nhãn từng trang (`doc, page, label, vn_ratio, method`).
- `qc/docs_qc.csv`: tổng hợp theo báo cáo.
- `qc/cache/ABB_2023.jsonl`: checkpoint.

### 5.4. Cell #8: dọn QC

```python
for b in BANKS:
  for fn, key in [('docs_qc.csv', ['doc']), ('sent_qc.csv', ['doc']), ('pages_qc.csv', ['doc', 'page'])]:
    ...
```

Chạy nguyên cell, không in gì. Việc nó làm: bỏ dòng thuộc báo cáo ngoài 2016–2025 và dòng trùng. Chạy an toàn dù file chưa tồn tại (có kiểm tra `p.exists()`).

### 5.5. Xem tận mắt một trang đã trích

```python
txt = (D('ABB')/'text'/'ABB_2023.txt').read_text(encoding='utf-8').split('\f')
print(len(txt), 'trang')
print(txt[9][:600])          # trang số 10 (chỉ số 9)
```

Mẹo: `txt[p-1]` là trang `p`. Nhìn vào đoạn text đó bạn sẽ thấy ngay chữ có sạch không, có bị **dính chữ** (`hệthống`) hay mất dấu không.

Xem nhãn các trang trong một báo cáo:

```python
pq = pd.read_csv(D('ABB')/'qc'/'pages_qc.csv')
print(pq[pq.doc=='ABB_2023'].label.value_counts())
print(pq[pq.doc=='ABB_2023'].method.value_counts())
```

---
