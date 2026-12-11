---
name: end-session
description: Kết thúc buổi học — lưu tiến độ vào progress.md/bai-gan-nhat.md, tạo nhánh session, commit, push, merge vào master và push master. Dùng khi người học gõ /end-session [ghi chú ngắn].
---

# Kết thúc buổi học (`/end-session`)

Kết thúc session hiện tại. Tham số tùy chọn là `[ghi chú ngắn]` mà người học nhập kèm sau lệnh `/end-session` (có thể trống). Làm luôn, không hỏi lại người học.

## Thiết lập cho Antigravity
- Nếu cần gọi subagent `merger` ở bước 2.6 mà chưa đăng ký trong cuộc hội thoại này: đọc `.claude/agents/merger.md` và dùng `define_subagent` (`EnableWriteTools: true`) trước khi gọi `invoke_subagent`.
- Các lệnh git kết nối remote (`git fetch`, `git pull`, `git push`): thử chạy bình thường trước; nếu bị chặn mạng trong sandbox thì chạy lại đúng lệnh đó với `BypassSandbox: true`.

## 1. Lưu tiến độ trước khi đóng
- Đảm bảo cột Ghi chú của Ngày đang học trong `progress.md` ghi rõ bước dở dang (vd "đang chờ luyện lại lần 1 Phần 2") để lần sau `/daily` học tiếp đúng chỗ.
- Đảm bảo `bai-gan-nhat.md` giữ phần chữa chưa đọc và/hoặc đề đang chờ làm (`- CHƯA LÀM`), theo quy tắc trong `/daily`.

## 2. Git
1. `git status --short`. Nếu không có thay đổi nào: báo người học và dừng.
2. Tạo nhánh mới từ `master`: `session/<YYYY-MM-DD>-day-<N>` (N = ngày đang học trong `progress.md`; nếu tên đã tồn tại thì thêm `-2`, `-3`).
3. `git add -A`, commit với message tiếng Anh ngắn tóm tắt buổi học (dòng đầu dạng `Day N: <việc chính>`, các dòng sau liệt kê thay đổi; nếu người học có ghi chú thêm thì lồng vào phần tóm tắt).
4. `git push -u origin <nhánh>`.
5. `git checkout master`, `git fetch`, `git pull --ff-only` (lấy bài từ máy khác nếu có), rồi `git merge --no-ff <nhánh>` (message mặc định), `git push origin master`.
6. Nếu pull không fast-forward được, merge bị xung đột, hoặc push `master` bị từ chối vì `master` trên origin đã có bài mới: KHÔNG force push. Nhánh session đã push ở bước 4 nên bài không mất. Gọi subagent `merger` (như `/merge-session`) để gộp `origin/master` và nhánh session vào `master`, rồi push `master`.
7. Lỗi khác: dừng, báo nguyên văn lỗi.

## 3. Báo cáo
Ngắn gọn bằng tiếng Việt: tên nhánh, mã commit, đã merge và push `master` chưa, và lần sau `/daily` sẽ tiếp tục từ bước nào.
