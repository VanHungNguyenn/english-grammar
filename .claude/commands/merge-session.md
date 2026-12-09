---
description: Gộp tiến độ học ở máy/tab khác (một nhánh session) vào master, tự giải xung đột file học
argument-hint: [tên nhánh, có thể trống]
---

Gộp bài học từ nơi khác vào master. Tham số: `$ARGUMENTS` (tên nhánh, có thể trống).

1. `git status --short`. Có thay đổi chưa commit: commit trước vào nhánh `session/<YYYY-MM-DD>-day-<N>-wip` rồi merge vào master như `/end-session` (chưa push), để không mất bài đang làm.
2. `git fetch --all --prune`. Đứng ở `master`.
3. Chọn nguồn:
   - Có `$ARGUMENTS`: dùng `origin/<nhánh>` (hoặc nhánh cục bộ nếu không có trên origin).
   - Trống: liệt kê các nhánh `origin/session/*` và `origin/master` có commit chưa nằm trong master (`git branch -r --no-merged master`). Không có -> báo "không có gì để gộp" và dừng. Có một -> dùng nó. Có nhiều -> gộp lần lượt từ cũ đến mới (theo ngày trong tên nhánh).
4. Với mỗi nguồn: gọi subagent `merger` với `nguồn`. Đọc báo cáo.
5. Nếu merger báo xong: `git push origin master`. Nếu merger dừng vì chỗ không chắc: trình bày nguyên văn cho người học, hỏi chọn bên nào, rồi gọi lại merger kèm quyết định.
6. Báo ngắn: đã gộp gì, các Ngày giờ ở trạng thái nào, lần sau `/daily` sẽ học ngày nào.
