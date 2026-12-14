@AGENTS.md

# quan-ly-quan

- Trả lời bằng tiếng Việt.
- App thuần HTML/JS/CSS (PWA), không bước build, không thêm framework hay thư viện ngoài. Script nạp theo thứ tự trong `index.html`.
- `js/store.js` là lớp lưu trữ duy nhất (IndexedDB); mọi màn hình đọc/ghi qua `Store`. `js/calc.js` là các phép tính (giá vốn, tồn kho, khuyến mãi, lương, công nợ). `js/sync.js` đồng bộ online qua Supabase. Từng màn hình nằm trong `js/views/`.
- Không commit file `*.txt`, `pass*` (mật khẩu), đã chặn trong `.gitignore`.
