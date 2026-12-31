# Dự án Thiết kế Mạng máy tính (Doanh nghiệp, cỡ vừa)

Báo cáo nhóm môn **Quản trị mạng / Thiết kế mạng máy tính**, viết bằng LaTeX (pdfLaTeX).

## Cấu trúc dự án

- `main.tex` — Thư viện, thiết lập định dạng, trang bìa, lời cảm ơn, từ viết tắt và nạp nội dung
- `chapters/` — Nội dung từng chương (`chuong1` → `chuong6`) và bảng phân công (`pccv.tex`)
- `appendices/` — Phụ lục kế hoạch làm việc, phân công và nhật ký dự án
- `figures/` — Hình ảnh sơ đồ mạng và ảnh chụp mô phỏng
- `references.bib` — Tài liệu tham khảo (BibTeX)

## Cách biên dịch

Sử dụng **pdfLaTeX**:

```bash
latexmk -pdf main.tex
```
