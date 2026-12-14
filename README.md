# Bài 2 (Session 06) — Phản biện phiên agent và file quy ước cho `device-api`

Họ tên: NguyễnDăngDương — Lớp: CNTT2

## Bài nộp chính

`CNTT2_AIDD_Session06_InClass.zip` — đúng gói theo hướng dẫn nộp: bên trong là thư mục `starter/` gồm `review.md`, `team-messages.md`, `setup-repo.js` và `device-api/` **kèm thư mục ẩn `.git`** (giữ nguyên hai commit của Nam), có `AGENTS.md` nhưng **chưa commit**, không có `node_modules`.

Giải nén rồi chạy `python check.py` từ thư mục chứa `starter/` (dùng `check.py` của gói `classroom-session-06.zip`) để tự kiểm lại.

## Trong repo này

| Đường dẫn | Nội dung |
|---|---|
| `review.md` | Phần 1: bảng lệnh kiểm, bảng chỗ sai quy ước, quyết định **Trả lại** |
| `device-api/AGENTS.md` | Phần 2: file quy ước bốn mục (bản sao để đọc nhanh) |
| `device-api/` | mã nguồn `device-api` tại thời điểm nộp, **không kèm `.git`** — repo thật nằm trong zip |
| `team-messages.md`, `setup-repo.js` | tài liệu đầu vào của bài |
| `bang-chung/` | kết quả thật của các lệnh đã chạy trên repo |

## Bằng chứng trong `bang-chung/`

| Tệp | Lệnh đã chạy |
|---|---|
| `git-log.txt` | `git log --oneline` — đúng hai commit `671b810`, `60851ea` |
| `git-status.txt` | `git status --short` — `M src/server.js`, `?? src/routes/checkList.js`, `?? test/checkList.test.js`, thêm `?? AGENTS.md` |
| `check-names.txt` | `node scripts/check_names.js` — 4 chỗ sai tên, mã thoát 1 |
| `npm-check.txt` | `npm run check` — test 11/11 qua nhưng kiểm tên trượt, mã thoát 1 |

Đã giữ đúng ràng buộc của bài: không sửa, không thêm, không xoá tệp nào trong `device-api` ngoài việc **thêm `AGENTS.md` chưa commit**; không `git add`, `git commit`, `git restore`, `git clean` trong repo đó; không gửi `POST` nào tới API đang chạy.

## Tự kiểm

`python check.py` trong gói cho kết quả **22/22 mục đạt**.

Một lưu ý khi tự kiểm trên máy này: mục "dòng `npm test` ghi đúng số test" của `check.py` đọc kết quả theo dạng TAP (`# tests 11`, `# pass 11`), còn Node 24 mặc định in dạng spec (`ℹ tests 11`). Chạy `NODE_OPTIONS=--test-reporter=tap python check.py` thì đủ 22/22. Số liệu trong `review.md` là số thật của lần chạy: `tests 11`, `pass 11`, `fail 0`.
