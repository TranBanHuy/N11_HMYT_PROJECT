# [ĐIỀN M2: ML-Based Classification Ischaemic stroke and haemorrhagic stroke from Multi-frequency electrical impedance tomography]

Mẫu dự án học phần **Thống kê Y sinh và Khoa học Dữ liệu (BSDS)**.

> ### Mới bắt đầu? Đọc [QUICKSTART.md](QUICKSTART.md)
> Việc theo từng mốc: [M1](docs/milestones/M1.md) · [M2](docs/milestones/M2.md) · [M3](docs/milestones/M3.md) · [M4](docs/milestones/M4.md) | [Lỗi thường gặp](docs/FAQ.md) | [Dự án ví dụ](https://github.com/fossbk-spec/bsds-project-template/tree/example)
>
> Tạo repo nhóm bằng **Use this template**, đặt tên `bsds-<mã lớp>-nhom<hai chữ số>`, chọn **Private**, mời bạn cùng nhóm và giảng viên (`fossbk-spec`). Đến hạn, giảng viên lấy phiên bản trên `main`. **Không đưa dữ liệu bệnh nhân, thông tin cá nhân, dữ liệu có thoả thuận truy cập hoặc khoá bí mật lên GitHub.**
> Sau khi tạo repo nhóm, xoá khối này và thay tiêu đề.

## 1. Mục tiêu dự án
[ĐIỀN M2: Khám phá cấu trúc, chất lượng và sự khác biệt tín hiệu EIT giữa ba nhóm phân loại chính (**healthy**, **ischaemia**, **haemorrhage**) trên tập dữ liệu 34 record (28 bệnh nhân), đồng thời xác định các ràng buộc thiết kế cho bước kiểm định và mô hình hoá tiếp theo:
- Đánh giá mức độ cân bằng nhãn ở mức bệnh nhân so với mức record.
- Kiểm tra tỷ lệ và cơ chế dữ liệu thiếu theo kênh, tần số và nhóm bệnh lý.
- Làm cơ sở thiết kế chiến lược chia tập huấn luyện/kiểm thử theo `Patient_ID` (tránh rò rỉ thông tin từ đo lặp) và đánh giá tính khả thi của các nhóm con (`small ischaemia`, `small haemorrhage`).]

## 2. Mô tả dữ liệu
[ĐIỀN M2: - **Nguồn gốc & định dạng:** Dữ liệu EIT đa tần số được nạp qua `eit_utils.load_dataset()`, dạng tensor `(34, 930, 17)` (`float64`, khoảng giá trị điện áp từ `-44.24` đến `27.25`), kèm bảng metadata (`Record_Index`, `NameTag`, `Patient_ID`, `Classification`, `SubClassification`, `Diagnosis`, `Comments`, `Removed_0based`).
- **Cỡ mẫu & phân bố nhãn:**
  - Tổng cộng **34 record**, tương ứng **28 bệnh nhân** sau khi gộp `a/b`:
    - `healthy`: 10 record / 10 bệnh nhân
    - `ischaemia`: 14 record / 10 bệnh nhân (`big ischaemia`: 6, `small ischaemia`: 4)
    - `haemorrhage`: 10 record / 8 bệnh nhân (`big haemorrhage`: 5, `small haemorrhage`: 3)
  - Có **6 bệnh nhân** đo lặp 2 record (`Patient_04`, `Patient_06`, `Patient_12`, `Patient_19`, `Patient_23`, `Patient_25`); nhóm `healthy` không có đo lặp.
- **Biến chính & tần số:** 930 kênh đo × 17 tần số (Hz): `5, 10, 20, 100, 200, 300, 400, 500, 600, 700, ...` (chi tiết đầy đủ trong notebook).
- **Chất lượng / dữ liệu thiếu:** Không có kênh mất lẻ theo tần số; 10/34 record có kênh mất toàn bộ 17 tần số (cao nhất `Patient_25a`: 38 kênh / 4.09%, `Patient_11`: 35 kênh / 3.76%). Có 846/930 kênh xuất hiện ở mọi record và 905/930 kênh có mặt ở ít nhất 90% record.
- **Giấy phép & quyền truy cập:** 
## 3. Quy trình làm việc
Dữ liệu thô → `notebooks/01_cleaning` → `02_eda` → `03_inference` → `reports/`.

[ĐIỀN M3: Dữ liệu thô → `notebooks/01_cleaning` → `02_eda` → `03_inference` → `reports/`.

- **EDA hiện có (`01. Phân tích khám phá dữ liệu (EDA)`):** Kiểm tra cấu trúc tensor/metadata, phân bố nhãn & đo lặp, thống kê dữ liệu thiếu theo record/kênh/tần số/nhóm, xuất bảng/hình qua `eit_utils.savetab` và `eit_utils.savefig`.]

## 4. Cài đặt và thực thi
Cần Python 3.12 trở lên và Git (hoặc dùng GitHub Codespaces). Chạy được trên Windows, macOS, Linux.

```bash
python run.py setup       # cài đặt, chạy một lần
python run.py data        # lấy hoặc sinh dữ liệu
python run.py analysis    # chạy notebook theo thứ tự
python run.py check       # kiểm tra theo mốc trong project.yml; thêm M1..M4 để chọn mốc
python run.py report      # sinh báo cáo tiến độ
```

Kết quả mỗi mục kiểm tra là `ĐẠT`, `LỖI` hoặc `CHƯA KIỂM TRA`.

## 5. Giới hạn của nghiên cứu
[ĐIỀN M4: cỡ mẫu nhỏ (n = 28 bệnh nhân; nhóm con small ischaemia n = 4, small haemorrhage n = 3), sai lệch đo lặp giữa các nhóm (healthy không có record a/b), kênh thiếu không đều giữa các nhóm, phạm vi áp dụng lâm sàng]

---

## Lộ trình nộp

| Mốc | Tuần | Biểu mẫu và sản phẩm |
|---|---|---|
| M1 | 4 | `01` bản ý tưởng |
| M2 | 8 | `01`, `02`, `03`, `05`, kế hoạch `04`, sàng lọc đạo đức `07` phần A |
| M3 | 12 | Cập nhật `04`, `05`; nháp `06` |
| M4 | 15 | `06`, `07` đầy đủ, `08`, khai báo AI, sổ tuyên bố |

Trường cần điền có dạng `[ĐIỀN Mx: ...]`, trong đó `Mx` là mốc phải hoàn thành. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

Xem [CONTRIBUTING.md](CONTRIBUTING.md), [rubric](docs/RUBRIC.md) và [checklist nộp bài](docs/SUBMISSION_CHECKLIST.md).

## Chuyển dự án thành case study
Điền `reports/case_study/`, rồi chạy `python run.py export`. Script từ chối nếu thiếu: đồng ý công bố của mọi thành viên; dữ liệu được phép phân phối lại; `python run.py check M4` đạt toàn bộ; giảng viên duyệt. Dự án không bắt buộc trở thành case study.

Mã ghi hình và kết quả phải lấy đường dẫn từ `src/paths.py` (`FIGURES`, `REPORT`) để chạy được trong gói đã xuất.

## Giấy phép
Mã nguồn của mẫu: MIT (`LICENSE`). Biểu mẫu và tài liệu: CC BY 4.0 (`LICENSE-docs`). Chi tiết: [LICENSE_NOTES.md](LICENSE_NOTES.md).
