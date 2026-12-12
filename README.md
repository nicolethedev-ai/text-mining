# Phương pháp đo lường mức độ chuyển đổi số của ngân hàng thương mại từ báo cáo thường niên

*Phương pháp phân tích văn bản (text-as-data) — phần Phương pháp nghiên cứu*

---

## 1. Tổng quan

Nghiên cứu đo lường mức độ chuyển đổi số (DT) của ngân hàng $i$ trong năm $t$ bằng tần suất xuất hiện của các từ khóa chuyển đổi số trong báo cáo thường niên (BCTN). Mẫu gồm 27 ngân hàng thương mại (NHTM) Việt Nam, giai đoạn 2016–2025, với 268 báo cáo.

Quy trình gồm tám bước, mỗi bước có một cổng kiểm soát chất lượng (Bảng 1):

```
PDF → trích văn bản theo trang (OCR các trang hỏng) → làm sạch → tách câu và chuỗi âm tiết
    → xây dựng từ điển (seed → ứng viên → gán nhãn) → đo chỉ số DT → kiểm định → bảng panel
```

**Bảng 1. Các cổng kiểm soát chất lượng**

| Cổng | Nội dung kiểm tra | Điều kiện đạt |
|---|---|---|
| G1 | Kiểm kê dữ liệu | Tên tệp đúng mẫu, không trùng, mở được, không thiếu năm ngoài danh sách đã khai báo |
| G2 | Trích xuất văn bản | Tỷ lệ trang hỏng sau OCR không quá 5% |
| G3 | Làm sạch và tách câu | Tỷ lệ âm tiết hợp lệ từ 97% trở lên; câu rác không quá 5%; độ dài báo cáo không lệch bất thường |
| G4 | Từ điển | Mọi ứng viên từ khóa đã được gán nhãn |
| G5 | Độ chính xác (precision) | Ít nhất 90% mẫu kiểm định đã được gán nhãn |
| G6 | Độ phủ (recall) | Ít nhất 90% mẫu kiểm định đã được gán nhãn |

**Nguyên tắc xuyên suốt:** báo cáo không đạt chất lượng bị loại và được ghi nhận, không để dữ liệu hỏng sinh ra một con số sai (mục 6).

---

## 2. Dữ liệu

- **Phạm vi.** 27 NHTM, giai đoạn 2016–2025, tối đa 10 báo cáo mỗi ngân hàng (tối đa 270 báo cáo). Thu thập được 268 báo cáo.
- **Quy ước tên tệp.** `<MÃ>_BCTN_<NĂM>.pdf`; mã ngân hàng và năm được tách bằng biểu thức chính quy.
- **Dữ liệu không cân bằng.** Một số ngân hàng không có BCTN ở một số năm do nguồn dữ liệu. Các trường hợp này được khai báo trước theo từng ngân hàng: PGB (năm 2017) và VBB (năm 2016). Cổng G1 chỉ báo lỗi với năm thiếu nằm ngoài danh sách khai báo.
- **Phạm vi năm.** Báo cáo ngoài giai đoạn 2016–2025 (như năm 2015, nếu đã thu thập) không thuộc mẫu nghiên cứu: không được dùng để xây dựng từ điển, tính chỉ số hay đưa vào bảng panel.

---

## 3. Trích xuất văn bản từ PDF

1. **Đọc PDF** bằng PyMuPDF, lấy văn bản theo khối đoạn văn (không theo dòng) để câu không bị cắt giữa chừng.
2. **Phân loại từng trang** thành sáu nhãn:

   | Nhãn | Tiêu chí |
   |---|---|
   | `scan` | Dưới 20 ký tự, tức gần như không có lớp văn bản |
   | `ok_num` | Dưới 40 chữ cái (trang bảng số liệu) |
   | `ok_vi` | Tỷ lệ ký tự có dấu tiếng Việt từ 15%, hoặc tỷ lệ từ chức năng tiếng Việt từ 5% |
   | `ok_en` | Tỷ lệ từ chức năng tiếng Anh từ 8% (trang tiếng Anh không bị coi là lỗi) |
   | `garbled` | Có văn bản nhưng không thuộc các nhóm trên (nghi lỗi font hoặc mất dấu) |

3. **OCR tự động** các trang `scan` và `garbled` bằng Tesseract (mô hình `tessdata_best`, ngôn ngữ `vie`, 250 dpi), chạy song song theo trang và lưu điểm dừng sau mỗi trang. Tổng cộng 4307 trang được OCR tự động trên 29250 trang của toàn mẫu.
4. **Cổng G2.** Báo cáo còn hơn 5% số trang hỏng sau OCR bị đánh dấu không đạt. Vì bộ phân loại dựa chủ yếu vào tỷ lệ ký tự có dấu tiếng Việt, trang song ngữ, trang danh sách địa chỉ và trang toàn tên riêng tiếng Anh có thể bị gắn nhãn `garbled` nhầm.
Kiểm tra trực tiếp các trang bị gắn nhãn của SGB_2018 (trang 35, 62, 70, 71) cho thấy đó là sơ đồ tổ chức, mạng lưới chi nhánh và danh sách ngân hàng đại lý, đều là văn bản đọc được.
Do đó báo cáo trượt G2 vẫn được giữ nếu chất lượng câu rất cao (từ 99% âm tiết hợp lệ và không quá 2% câu rác). Báo cáo thiếu dữ liệu G2 không được áp dụng ngoại lệ này.

---

## 4. Tiền xử lý văn bản

Mỗi báo cáo được chuyển thành tập các câu đã làm sạch theo các bước sau.

1. **Loại tiêu đề và chân trang lặp.** Khối văn bản (sau khi thay số bằng `#`) lặp lại ở ít nhất 30% số trang và ít nhất 4 trang, ngắn hơn 150 ký tự.
2. **Loại khối bảng số liệu.** Khối có ít chữ cái hoặc có tỷ lệ chữ số trên 40%.
3. **Tách câu** theo dấu `. ! ? ;` khi từ kế tiếp viết hoa hoặc là số; không tách sau các viết tắt (TP., ThS., TS....); ký hiệu gạch đầu dòng được dùng làm điểm ngắt.
4. **Chuẩn hóa văn bản.**
   - Chuẩn hóa Unicode NFC.
   - Xử lý viết tắt và thuật ngữ viết hoa trước khi hạ chữ thường, để phân biệt `AI` (trí tuệ nhân tạo) với `ai` (đại từ): `AI → trí tuệ nhân tạo`, `CNTT → công nghệ thông tin`.
   - Thống nhất cách viết: `e-KYC → ekyc`, `big-data → big data`, `hoá → hóa`, `thuỷ → thủy`, `kĩ → kỹ`.
   - Thay mọi chuỗi chữ số bằng ký hiệu `#`.
5. **Sửa lỗi dính chữ** do PDF mất khoảng trắng (ví dụ `tựđộng`, `hệthống`): token không phải âm tiết hợp lệ được tách lại thành các âm tiết đã xuất hiện ít nhất 3 lần trong toàn bộ dữ liệu, ưu tiên cách tách có ít âm tiết nhất.
6. **Loại câu rác và câu lặp.** Loại câu có dưới 80% âm tiết hợp lệ (lỗi font hoặc OCR), câu quá ngắn, và câu lặp nguyên văn trong cùng một báo cáo (chỉ giữ một lần).

**Đơn vị đo là âm tiết.** Tách từ tiếng Việt tự động (PyVi, underthesea) có sai số trên văn bản PDF và OCR, và có thể cắt vỡ cụm thuật ngữ như *chuyển đổi số*. Vì vậy từ điển được khớp trực tiếp trên chuỗi âm tiết (mục 6), và tần suất được chuẩn hóa theo 10.000 âm tiết.

**Không loại từ dừng khi đo.** Loại từ dừng trước khi khớp có thể làm mất thành phần của cụm (ví dụ *số* trong *chuyển đổi số*). Từ dừng chỉ được dùng ở bước tìm ứng viên từ khóa (mục 5.2).

**Kiểm tra G3.** 12 trên 268 báo cáo không đạt chất lượng câu (tỷ lệ âm tiết hợp lệ dưới 97% hoặc trên 5% câu rác); danh sách các báo cáo bị loại nêu ở mục 6.

---

## 5. Xây dựng từ điển từ khóa

Nghiên cứu dùng **một từ điển chung cho mọi ngân hàng**, vì nếu mỗi ngân hàng dùng từ điển riêng thì chỉ số không so sánh được trong hồi quy dữ liệu bảng.

### 5.1. Từ điển khởi đầu (seed)

Cấu trúc nhóm từ khóa kế thừa cách tiếp cận của Bùi Huy Trung & Phạm Thị Tuyết (2025), gồm bảy nhóm D_INFRA, D_PAY, IB, MB, CR, AML và FINTECH, vốn dựa trên cách làm của Kriebel & Debener (2019). Bài báo này không công bố danh sách từ khóa cụ thể, nên các từ khóa của nghiên cứu này do tác giả tự xây dựng từ kiến thức lĩnh vực, sau đó được mở rộng và kiểm chứng bằng dữ liệu (mục 5.2–5.3). Bảy nhóm được gộp thành sáu nhóm công nghệ; thêm nhóm `chung` cho khái niệm chuyển đổi số nói chung.

**Bảng 2. Nhóm từ khóa của từ điển và tương ứng với khung tham khảo**

| Nhóm | Nội dung | Tương ứng khung tham khảo | Ví dụ |
|---|---|---|---|
| `chung` | Chuyển đổi số nói chung | (bổ sung) | chuyển đổi số, ngân hàng số, số hóa |
| `ai_data` | Trí tuệ nhân tạo, dữ liệu | AML | trí tuệ nhân tạo, học máy, dữ liệu lớn |
| `bao_mat` | Bảo mật, định danh, xác thực | CR | sinh trắc học, ekyc, chữ ký số |
| `thanh_toan` | Thanh toán số | D_PAY | ví điện tử, mã qr |
| `kenh_sanpham` | Kênh và sản phẩm số | IB, MB | internet banking, mobile banking |
| `ha_tang` | Hạ tầng công nghệ và fintech | D_INFRA, FINTECH | điện toán đám mây, blockchain |
| `thuong_hieu` | Tên nền tảng riêng của từng ngân hàng | (không có) | Chỉ để mô tả, **không tính vào chỉ số** |

Từ khóa quá mơ hồ cố ý không đưa vào seed (`số` đứng một mình, `ứng dụng`, `công nghệ thông tin`). Từ mơ hồ cần thiết được gắn **điều kiện ngữ cảnh**: chỉ tính khi có một cụm ngữ cảnh trong cửa sổ ±8 âm tiết. Từ điển seed gồm 81 từ khóa.

### 5.2. Mở rộng từ điển bằng ứng viên từ khóa

1. Chia câu thành **câu DT** (chứa ít nhất một từ seed) và **câu còn lại**.
2. Với mọi cụm 1–4 âm tiết, xếp hạng bằng **log-odds có prior thông tin** (Monroe, Colaresi & Quinn, 2008), so sánh tần suất trong câu DT với câu còn lại của cùng dữ liệu. Cách này đo mức "đặc trưng cho nội dung DT", không phải đặc trưng của riêng một ngân hàng.
3. **Bộ lọc.** Cụm xuất hiện ít nhất 3 lần ở ít nhất 3 báo cáo; điểm $z \ge 2{,}5$; không bắt đầu hoặc kết thúc bằng từ dừng; loại các "mảnh vỡ" của cụm dài hơn (ví dụ *chuyển đổi* khi đã có *chuyển đổi số* với tần suất gần bằng). Giữ tối đa 400 ứng viên.
4. **Từ dừng** gồm ba nguồn: danh sách cơ sở, danh sách bổ sung do tác giả biên soạn cho BCTN ngân hàng (tên báo cáo, chức danh, tên ngân hàng, địa danh, đơn vị tiền tệ, thời gian, từ ngữ quản trị chung), và từ dừng tính tự động theo thống kê (âm tiết có mặt trong ít nhất 95% báo cáo và thuộc top 300 tần suất). Các âm tiết thuộc từ điển hiện tại được bảo vệ, không bị coi là từ dừng.
5. Tùy chọn: mở rộng thêm bằng Word2Vec; kết quả chỉ là ứng viên để gán nhãn thủ công.

### 5.3. Gán nhãn thủ công

Có 400 ứng viên có điểm cao nhất được xem xét (giới hạn tối đa của bước tìm ứng viên), trong đó 103 ứng viên được nhận. Mỗi ứng viên được gán nhãn `DT` hoặc `khac` và gán vào một nhóm.

**Tiêu chí.** Nhận từ khóa nói về công nghệ, kênh số hoặc quy trình số. Loại khẩu hiệu mơ hồ, từ có nghĩa khác trong ngữ cảnh khác, tên phòng ban và chức danh. Tên sản phẩm riêng của một ngân hàng chuyển vào nhóm `thuong_hieu`.

Từ điển cuối cùng có 184 từ khóa (81 từ khóa seed và 103 từ khóa được nhận từ ứng viên), trong đó 174 từ khóa được tính vào chỉ số và 10 từ khóa thương hiệu chỉ dùng để mô tả. Phân bố theo nhóm: `kenh_sanpham` 38, `ha_tang` 33, `ai_data` 32, `thanh_toan` 25, `bao_mat` 24, `chung` 22, `thuong_hieu` 10.

---

## 6. Đo lường chỉ số DT

**Bộ khớp.** Từ điển được khớp trên chuỗi âm tiết theo nguyên tắc **leftmost-longest, không chồng lấn**: cụm dài nhất được ưu tiên và mỗi âm tiết chỉ thuộc một lần khớp, nên *ngân hàng số* không bị đếm thêm *ngân hàng*. Từ khóa của từ điển được chuẩn hóa bằng đúng quy trình như văn bản để khớp một-một.

**Chỉ số chính** là tần suất từ khóa trên 10.000 âm tiết:

$$
DT_{i,t} \;=\; \frac{\text{số lần khớp từ khóa DT trong BCTN của ngân hàng } i \text{ năm } t}{\text{số âm tiết đã làm sạch của báo cáo đó}} \times 10{.}000
$$

Phép đo này tương ứng phương pháp tỷ lệ tần suất từ, với mẫu số là số âm tiết sau làm sạch thay vì tổng số từ. Trong hồi quy sử dụng $DT^{\ln}_{i,t} = \ln(1 + DT_{i,t})$ để giảm lệch phải.

**Bảng 3. Các biến thể dùng kiểm tra độ bền**

| Biến thể | Ý nghĩa |
|---|---|
| `dt_sent_share` | Tỷ lệ câu có chứa từ khóa DT (ít phụ thuộc độ dài báo cáo) |
| `dt_per10k_all` | Mẫu số tính cả các khối bảng số liệu |
| `dt_breadth` | Số từ khóa DT khác nhau được sử dụng |
| Chỉ số theo nhóm | Tần suất riêng từng nhóm công nghệ (không gồm `thuong_hieu`) |

**Xử lý báo cáo không đạt chất lượng.** Báo cáo có trích xuất không đạt (G2) mà chất lượng câu không đủ cao để được giữ lại (mục 3), hoặc có tỷ lệ âm tiết hợp lệ dưới 97%, hoặc có trên 5% câu rác (G3), thì có chỉ số bằng NaN và bị loại khỏi bảng panel. Báo cáo chỉ có độ dài bất thường (dưới 0,4 hoặc trên 2,5 lần trung vị của chính ngân hàng đó) được giữ lại nhưng bị ghi nhận và kiểm tra thủ công, vì báo cáo dài có thể đính kèm toàn bộ báo cáo tài chính và làm loãng mẫu số.

Có 14 báo cáo bị loại: 12 báo cáo không đạt chất lượng câu (ABB_2025, BAB_2017, BAB_2023, CTG_2024, EIB_2022, HDB_2020, KLB_2022, LPB_2025, NVB_2019, PGB_2022, SGB_2024, VIB_2022) và 2 báo cáo thiếu dữ liệu kiểm tra trích xuất G2 (VBB_2017, VBB_2018).

---

## 7. Kiểm định chỉ số

**Bảng 4. Kết quả kiểm định**

| Kiểm định | Cách thực hiện | Kết quả |
|---|---|---|
| **Độ chính xác (precision)** | Lấy mẫu có phân tầng theo từ khóa (tối đa 3 lần khớp mỗi từ khóa, tổng 150 mẫu). Người gán nhãn đọc ngữ cảnh và xác định lần khớp có đúng nghĩa DT không. Khoảng tin cậy 95% theo Wilson. | 0,947 (KTC 95%: 0,898–0,973) |
| **Từ khóa nhiễu** | Từ khóa có precision dưới 0,5 với ít nhất 3 mẫu | Không có từ khóa nào |
| **Độ đồng thuận** | Người gán nhãn thứ hai gán ít nhất 30 dòng; tính hệ số Cohen's kappa | $\kappa$ = 0,832 (n = 150) |
| **Độ phủ (recall)** | Lấy mẫu trong "vùng nghi ngờ" (xem bên dưới) | 0,71 (khoảng 0,65–0,77) |
| **Độ bền** | Hệ số Spearman giữa chỉ số chính và các biến thể (Bảng 5) | Xem Bảng 5 |
| **Tương quan với độ dài báo cáo** | Spearman giữa chỉ số và độ dài báo cáo (gần 0 là tốt) | 0,083 |
| **Ổn định xếp hạng** | Spearman về thứ hạng giữa các ngân hàng ở hai năm liền kề | 0,38–0,75 giữa các cặp năm liền kề (trung vị 0,65; 22–26 ngân hàng mỗi cặp) |
| **Biến động bất thường** | Năm có thay đổi $\Delta \ln(1 + DT)$ lệch hơn 2 độ lệch chuẩn của chính ngân hàng đó, được kiểm tra thủ công | 8 trường hợp (ACB 2019, BVB 2022, CTG 2023, HDB 2021, MSB 2022, STB 2023, VAB 2021, VIB 2018), lệch từ 2,0 đến 2,3 độ lệch chuẩn; kết quả kiểm tra thủ công: {{ket_qua_kiem_tra_thu_cong}} |

**Về độ phủ.** DT chỉ chiếm vài phần trăm số câu, nên lấy ngẫu nhiên toàn bộ gần như không có câu DT nào. Thay vào đó lấy mẫu trong "vùng nghi ngờ", gồm các câu không khớp từ điển nhưng có tín hiệu yếu (như *số*, *trực tuyến*, *nền tảng*, *dữ liệu*). Tỷ lệ câu DT trong vùng này được dùng để ước lượng số câu bị sót, từ đó suy ra recall. Ước lượng giả định ngoài vùng nghi ngờ không còn câu DT.

**Bảng 5. Độ bền của chỉ số chính (hệ số Spearman với chỉ số gốc)**

| Biến thể | Spearman |
|---|---|
| Bỏ từ khóa nhiễu | 1,000 |
| Bỏ lần lượt từng nhóm (khoảng nhỏ nhất–lớn nhất) | 0,937–0,992 |
| Mẫu số gồm bảng số liệu | 0,983 |
| Tỷ lệ câu có DT | 0,860 |
| Số từ khóa khác nhau (`dt_breadth`) | 0,642 |

Biến thể `dt_breadth` đo một khía cạnh khác (độ phong phú của từ khóa chứ không phải tần suất) nên hệ số tương quan thấp hơn các biến thể còn lại là điều dự kiến.

---

## 8. Bảng dữ liệu panel

Chỉ giữ các báo cáo đạt kiểm tra chất lượng và nằm trong giai đoạn 2016–2025. Bảng gồm `bank`, `year`, `dt_per10k`, `dt_ln`, `dt_sent_share`, `dt_breadth`, cùng `dt_ln_L1`, `dt_ln_L2` (chỉ số trễ 1 và 2 năm, dùng cho kiểm định độ bền và System GMM; biến trễ của các năm đầu mẫu để trống).

Panel gồm 254 quan sát của 27 ngân hàng và không cân bằng do năm thiếu hoặc báo cáo bị loại ở các mục trên. Thống kê mô tả của chỉ số chính: trung bình 41,66, độ lệch chuẩn 20,20, nhỏ nhất 0,00, lớn nhất 133,26 (số lần trên 10.000 âm tiết).

Bảng này được ghép với biến phụ thuộc và biến kiểm soát từ báo cáo tài chính theo `bank` và `year` để ước lượng mô hình hồi quy dữ liệu bảng ở bước tiếp theo.


![Bảng Dữ Liệu](_pooled/review/dt_trend.png)


---

## 9. Hạn chế

- Tần suất từ khóa phản ánh mức độ **đề cập và công bố** về chuyển đổi số, chưa chắc phản ánh mức độ **triển khai thực tế**.
- Báo cáo dài hơn có thể đề cập nhiều hơn. Tương quan giữa chỉ số và độ dài báo cáo (0,083) được báo cáo ở Bảng 4 để đánh giá ảnh hưởng này.
- Từ điển có thể bỏ sót thuật ngữ mới hoặc cách diễn đạt khác; recall ước lượng là 0,71 (khoảng 0,65–0,77), nên chỉ số có thể đo thiếu một phần nội dung chuyển đổi số.
- Thứ hạng giữa các ngân hàng thay đổi khá nhiều giữa các năm liền kề (Spearman 0,38–0,75, thấp nhất ở giai đoạn 2021–2023). Điều này phản ánh cả thay đổi thật trong mức độ công bố lẫn nhiễu đo lường, nên các kết quả hồi quy dựa trên biến thiên theo thời gian cần được diễn giải thận trọng.
- Đơn vị đo là âm tiết và từ khóa được khớp trực tiếp, nên các biến thể cách viết phải được liệt kê đầy đủ trong từ điển.
- Báo cáo bị loại do chất lượng văn bản (mục 6) làm giảm cỡ mẫu và có thể gây lệch chọn nếu việc loại tập trung ở một số ngân hàng hoặc năm cụ thể.

---

## 10. Đối chiếu với phương pháp tham khảo

**Bảng 6. Khác biệt so với phương pháp trong tài liệu tham khảo và lý do**

| Nội dung | Phương pháp tham khảo | Nghiên cứu này | Lý do |
|---|---|---|---|
| Tách từ | PyVi hoặc underthesea, nối bằng `_` | Khớp trên chuỗi âm tiết | Văn bản PDF và OCR có lỗi; tránh cắt vỡ cụm thuật ngữ |
| Từ dừng | Loại trước khi đếm | Không loại khi đo | Tránh mất thành phần của cụm (*số* trong *chuyển đổi số*) |
| Chỉ số | Tỷ lệ tần suất hoặc TF-IDF | Tỷ lệ tần suất trên 10.000 âm tiết | IDF tính theo từng ngân hàng bằng 0 với từ khóa xuất hiện ở mọi năm, làm thấp chỉ số của ngân hàng nhất quán về DT |
| Từ điển | Cố định, lấy từ tài liệu | Seed tự xây dựng, mở rộng bằng log-odds, gán nhãn thủ công | Bổ sung thuật ngữ đặc thù; kiểm soát chất lượng bằng precision và recall |

---

## Phụ lục A. Tham số của pipeline

| Bước | Tham số | Giá trị |
|---|---|---|
| OCR | Mô hình, ngôn ngữ, độ phân giải | `tessdata_best`, `vie`, 250 dpi |
| Cổng G2 | Tỷ lệ trang hỏng tối đa | 5% |
| Loại tiêu đề lặp | Ngưỡng lặp, độ dài tối đa | 30% số trang (tối thiểu 4 trang), dưới 150 ký tự |
| Loại bảng số liệu | Tỷ lệ chữ số tối đa | 40% |
| Loại câu rác | Tỷ lệ âm tiết hợp lệ tối thiểu | 80% |
| Cổng G3 | Tỷ lệ âm tiết hợp lệ, câu rác, độ dài | ≥ 97%, ≤ 5%, trong khoảng 0,4–2,5 lần trung vị |
| Sửa dính chữ | Tần suất tối thiểu của âm tiết | 3 |
| Ngữ cảnh từ mơ hồ | Cửa sổ | ±8 âm tiết |
| Tìm ứng viên | Cụm, số lần, số báo cáo, điểm $z$, số ứng viên | 1–4 âm tiết, ≥ 3, ≥ 3, ≥ 2,5, tối đa 400 |
| Từ dừng tự động | Tỷ lệ báo cáo, số lượng | ≥ 95%, top 300 |
| Kiểm định precision | Cỡ mẫu, số mẫu mỗi từ khóa, ngưỡng nhiễu | 150, 3, 0,5 (≥ 3 mẫu) |
| Kiểm định recall | Cỡ mẫu | 150 |
| Độ đồng thuận | Số dòng tối thiểu để tính kappa | 30 |

---

## Tài liệu tham khảo

- Bùi Huy Trung & Phạm Thị Tuyết (2025). Chuyển đổi số và rủi ro tài chính tại các ngân hàng thương mại: Bằng chứng thực nghiệm từ các ngân hàng thương mại Việt Nam. *Tạp chí Kinh tế - Luật và Ngân hàng*, 27(6), số 278, 27–40. https://doi.org/10.59276/JELB.2025.06.2931
- Kriebel, J., & Debener, J. (2019). The effect of digital transformation on bank performance. SSRN. https://dx.doi.org/10.2139/ssrn.3461594
- Monroe, B. L., Colaresi, M. P., & Quinn, K. M. (2008). Fightin' words: Lexical feature selection and evaluation for identifying the content of political conflict. *Political Analysis*, 16(4), 372–403. https://www.cambridge.org/core/services/aop-cambridge-core/content/view/81B3703230D21620B81EB6E2266C7A66/S1047198700002291a.pdf/fightin-words-lexical-feature-selection-and-evaluation-for-identifying-the-content-of-political-conflict.pdf
- Wilson, E. B. (1927). Probable inference, the law of succession, and statistical inference. *Journal of the American Statistical Association*, 22(158), 209–212. https://www.jstor.org/stable/2276774?seq=1
- Cohen, J. (1960). A coefficient of agreement for nominal scales. *Educational and Psychological Measurement*, 20(1), 37–46.
