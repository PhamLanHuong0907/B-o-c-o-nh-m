# Dự án Thiết kế Mạng máy tính (Doanh nghiệp, cỡ vừa)

Báo cáo nhóm môn **Quản trị mạng / Thiết kế mạng máy tính**, viết bằng LaTeX (XeLaTeX).

## Cấu trúc dự án

- `main.tex` — Tệp chính kết nối toàn bộ báo cáo
- `preamble.tex` — Cấu hình gói lệnh, font tiếng Việt và định dạng trang A4
- `frontmatter/` — Trang bìa (`cover.tex`) và danh mục từ viết tắt (`abbreviations.tex`)
- `chapters/` — Nội dung từng chương (`chuong1` → `chuong6`)
- `appendices/` — Phụ lục kế hoạch làm việc, phân công và nhật ký dự án
- `figures/` — Hình ảnh sơ đồ mạng và ảnh chụp mô phỏng
- `references.bib` — Tài liệu tham khảo (BibTeX)

## Cách biên dịch

Sử dụng **XeLaTeX** (khuyến nghị chạy 2 lần để cập nhật mục lục):

```bash
xelatex main.tex
xelatex main.tex
```
