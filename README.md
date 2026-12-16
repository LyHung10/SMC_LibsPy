# SMC_LibsPy

Kho lưu trữ các thư viện Python phục vụ xây dựng công cụ (tool) xử lý dữ liệu Excel, CSV, phân tích bảng tính và tự động hóa báo cáo.

## Danh sách thư viện trong repo

| Thư viện | Phiên bản | File lưu trữ | Vai trò chính |
| --- | --- | --- | --- |
| **pandas** | `3.1.2` | `pandas-3.1.2.tar.gz` | Xử lý, làm sạch, lọc, gộp và phân tích dữ liệu bảng |
| **polars** | `2.2.0` | `polars-2.2.0.tar.gz` | Xử lý dữ liệu bảng lớn siêu nhanh (đa luồng, Rust) |
| **numpy** | `2.5.5` | `numpy-2.5.5.tar.gz` | Tính toán mảng số học tốc độ cao (nền tảng của `pandas`) |
| **duckdb** | `2.0.1` | `duckdb-2.0.1.tar.gz` | Chạy truy vấn SQL phân tích trực tiếp trên CSV/Parquet/DataFrame |
| **openpyxl** | `3.1.5` | `openpyxl-3.1.5.tar.gz` | Đọc, chỉnh sửa và định dạng file Excel `.xlsx` / `.xlsm` |
| **xlsxwriter** | `3.3.6` | `xlsxwriter-3.3.6.tar.gz` | Tạo mới và xuất file `.xlsx` đẹp, nhiều biểu đồ & formatting |
| **pillow** | `13.0.0` | `pillow-13.0.0.tar.gz` | Xử lý hình ảnh (resize, convert) để chèn vào file Excel |

---

## Chi tiết chức năng từng thư viện

### 1. `pandas` (`3.1.2`)
- **Chức năng chính**: Thư viện trung tâm để làm việc với dữ liệu dạng bảng (`DataFrame`, `Series`).
- **Ứng dụng với Excel/CSV**:
  - Đọc và ghi `.xlsx`, `.csv`, `.parquet`, `.json`.
  - Lọc dòng, tách/gộp cột, xử lý giá trị thiếu (`NaN`), loại bỏ trùng lặp.
  - Gộp nhiều bảng/sheet (`merge`, `concat`), tổng hợp dữ liệu (`groupby`, `pivot_table`).

### 2. `polars` (`2.2.0`)
- **Chức năng chính**: Thư viện DataFrame hiệu năng cao viết bằng Rust, hỗ trợ xử lý đa luồng và *lazy evaluation* (tối ưu truy vấn trước khi chạy).
- **Khi nào nên dùng**: Khi file CSV hoặc dữ liệu bảng có hàng trăm nghìn đến hàng chục triệu dòng mà `pandas` xử lý chậm hoặc ngốn nhiều RAM.

### 3. `numpy` (`2.5.5`)
- **Chức năng chính**: Cung cấp cấu trúc mảng đa chiều (`ndarray`) và các phép toán vector hóa tốc độ cao.
- **Ứng dụng**: Tính toán số học hàng loạt trên cột dữ liệu, thống kê cơ bản, làm thư viện nền bắt buộc cho `pandas`.

### 4. `duckdb` (`2.0.1`)
- **Chức năng chính**: Hệ quản trị cơ sở dữ liệu phân tích nhúng (in-process OLAP SQL), không cần cài server.
- **Ứng dụng**:
  - Viết câu lệnh `SQL` (`SELECT`, `JOIN`, `GROUP BY`, `WINDOW FUNCTION`) trực tiếp trên file `.csv`, `.parquet` hoặc DataFrame của `pandas` / `polars`.
  - Tổng hợp dữ liệu lớn cực nhanh trước khi xuất ra Excel.

### 5. `openpyxl` (`3.1.5`)
- **Chức năng chính**: Đọc, chỉnh sửa file Excel có sẵn và ghi file `.xlsx` / `.xlsm`.
- **Ứng dụng**:
  - Đọc danh sách sheet, đọc/ghi từng ô (`cell`), giữ nguyên template hoặc macro (`.xlsm`).
  - Định dạng ô: font chữ, màu nền, viền (border), căn lề, gộp ô (`merge_cells`), định dạng số/tiền tệ/ngày tháng.
  - Chèn công thức Excel và chèn ảnh vào sheet.

### 6. `xlsxwriter` (`3.3.6`)
- **Chức năng chính**: Thư viện chuyên tạo mới và ghi file `.xlsx` với tốc độ nhanh và kiểm soát hiển thị chi tiết.
- **Ứng dụng**:
  - Xuất báo cáo Excel mới hoàn toàn với định dạng phức tạp, *conditional formatting* (tô màu theo điều kiện), *auto-filter*, *freeze panes*, chỉnh độ rộng cột.
  - Tạo biểu đồ Excel (Bar, Line, Pie, ...) trực tiếp từ dữ liệu.
  - **Lưu ý**: `xlsxwriter` chỉ hỗ trợ **tạo file mới**, không đọc hay sửa file `.xlsx` đã tồn tại (nếu cần sửa file có sẵn, dùng `openpyxl`).

### 7. `pillow` (`13.0.0`)
- **Chức năng chính**: Thư viện xử lý ảnh tiêu chuẩn trong Python (`PIL`).
- **Ứng dụng**: Resize, cắt, chuyển đổi định dạng ảnh (`.png`, `.jpg`, `.webp`) và là thư viện phụ trợ bắt buộc khi muốn chèn hình ảnh/logo/biểu đồ vào file Excel bằng `openpyxl`.

---

## Gợi ý chọn nhanh theo tác vụ

- **Đọc, lọc, gộp dữ liệu từ CSV / Excel thông thường**: `pandas` + `openpyxl`
- **Sửa nội dung hoặc format trên file Excel template có sẵn**: `openpyxl`
- **Xuất file Excel báo cáo mới nhiều sheet, đẹp, có biểu đồ**: `pandas` + `xlsxwriter`
- **Xử lý file dữ liệu rất lớn hoặc cần viết SQL trực tiếp**: `polars` / `duckdb`
- **Chèn logo, hình ảnh sản phẩm vào file Excel**: `openpyxl` (hoặc `xlsxwriter`) + `pillow`

---

## Cài đặt nhanh môi trường Python

Khuyến nghị cài đặt qua `pip` trong virtual environment (`.venv`):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install pandas numpy polars duckdb openpyxl xlsxwriter pillow
```
