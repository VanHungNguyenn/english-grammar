---
description: Kết thúc buổi học - lưu tiến độ, tạo nhánh, commit, push, merge vào master, push master
argument-hint: [ghi chú ngắn, có thể trống]
---

Kết thúc session hiện tại. Ghi chú thêm: `$ARGUMENTS` (có thể trống). Làm luôn, không hỏi lại người học.

## 1. Lưu tiến độ trước khi đóng
- Đảm bảo cột Ghi chú của Ngày đang học trong `progress.md` ghi rõ bước dở dang (vd "đang chờ luyện lại lần 1 Phần 2") để lần sau `/daily` học tiếp đúng chỗ.
- Đảm bảo `bai-gan-nhat.md` giữ phần chữa chưa đọc và/hoặc đề đang chờ làm (`- CHƯA LÀM`), theo quy tắc trong `/daily`.

## 2. Git
1. `git status --short`. Nếu không có thay đổi nào: báo người học và dừng.
2. Tạo nhánh mới từ master: `session/<YYYY-MM-DD>-day-<N>` (N = ngày đang học trong `progress.md`; nếu tên đã tồn tại thì thêm `-2`, `-3`).
3. `git add -A`, commit với message tiếng Anh ngắn tóm tắt buổi học (dòng đầu dạng `Day N: <việc chính>`, các dòng sau liệt kê thay đổi), kết thúc bằng dòng Co-Authored-By theo hướng dẫn attribution hiện hành.
4. `git push -u origin <nhánh>`.
5. `git checkout master`, `git fetch`, `git pull --ff-only` (lấy bài từ máy khác nếu có), rồi `git merge --no-ff <nhánh>` (message mặc định), `git push origin master`.
6. Nếu pull không fast-forward được, merge bị xung đột, hoặc push master bị từ chối vì master trên origin đã có bài mới: KHÔNG force push. Nhánh session đã push ở bước 4 nên bài không mất. Gọi subagent `merger` (như `/merge-session`) để gộp `origin/master` và nhánh session vào master, rồi push master.
7. Lỗi khác: dừng, báo nguyên văn lỗi.

## 3. Báo cáo
Ngắn gọn bằng tiếng Việt: tên nhánh, mã commit, đã merge và push master chưa, và lần sau `/daily` sẽ tiếp tục từ bước nào.
