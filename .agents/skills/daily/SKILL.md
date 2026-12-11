---
name: daily
description: Chạy một buổi học ngữ pháp tiếng Anh (khởi động, học bài, luyện tập, chữa bài, cập nhật tiến độ). Dùng khi người học gõ /daily [số ngày] hoặc yêu cầu bắt đầu/tiếp tục buổi học hôm nay.
---

# Buổi học ngữ pháp hằng ngày (`/daily`)

Điều phối một buổi học theo `CLAUDE.md`. Tham số tùy chọn là `[số ngày]` mà người học nhập kèm sau lệnh `/daily` (có thể trống).
Bạn là luồng chính: mọi bước chờ người học do bạn làm; subagent chỉ trả kết quả, không chờ.

## Thiết lập cho Antigravity (làm khi cần trong cuộc hội thoại)
- **Subagents**: Trước khi gọi `tutor`, `quizzer`, `reviewer` hoặc `merger` lần đầu trong cuộc hội thoại, đọc `.claude/agents/<tên>.md` và đăng ký bằng `define_subagent`:
  - `Name`: đúng tên agent (`tutor`, `quizzer`, `reviewer`, `merger`).
  - `Description`: lấy từ frontmatter của file `.claude/agents/<tên>.md`.
  - `SystemPrompt`: toàn bộ nội dung sau frontmatter YAML của file `.claude/agents/<tên>.md`.
  - `EnableWriteTools`: `false` cho `tutor` và `quizzer`; `true` cho `reviewer` và `merger`.
  - Sau khi đã đăng ký, gọi bằng `invoke_subagent`.
- **Lệnh Git với remote** (`git fetch`, `git pull`, `git push`): thử chạy bình thường trước; nếu bị chặn mạng trong sandbox thì chạy lại đúng lệnh đó với `BypassSandbox: true`.

## Quy tắc trình bày (áp dụng cho mọi bước)
- Giao bài **từng phần một**, không dồn 2-3 phần trong một tin nhắn. Chữa xong phần này mới giao phần tiếp.
- Khi chữa, mỗi câu phải kèm **đề gốc ngay phía trên** (trích nguyên văn), rồi bài làm của người học, rồi ✅/❌ + giải thích.
- Bài dịch đoạn văn (Phần 2 và bài luyện lại Phần 2) chữa **từng câu một** (người học yêu cầu, 2026-12-09): giao cả đoạn để người học thấy mạch chuyện, người học gửi từng câu; mỗi câu chữa ngay ở luồng chính (đề gốc, bài làm, phần đúng ✅, phần sai ❌ + bản sửa), rồi **in luôn đề câu tiếp theo** ở cuối tin nhắn, kèm một dòng "Ngữ cảnh" nhắc mốc thời gian của chuyện và người/vật đã xuất hiện ở các câu trước (để người học nhớ đây là một mạch chuyện: giữ thì, nhắc lại thì dùng `the`). Hết đoạn mới gọi `reviewer` với toàn bộ đề + bài làm để chấm điểm, kết luận và cập nhật `mistakes.md` / `vocab.md`; khi đó chỉ trình bày điểm, kết luận, bản hoàn chỉnh và lỗi lặp lại, không chữa lại từng câu.

## Lưu bài gần nhất (`bai-gan-nhat.md`)
Để người học bận vẫn xem lại được, mở tab mới vẫn học tiếp được:
- Chỉ dùng MỘT file `bai-gan-nhat.md`, ghi đè mỗi lần, không lưu lịch sử.
- Khi **chữa xong** một phần: ghi kết quả chữa đầy đủ (đề gốc, bài làm, ✅/❌ + giải thích, bản sửa, điểm, kết luận) vào file.
- Khi **giao đề**: ghi nguyên văn đề vào file, đánh dấu `- CHƯA LÀM`.
- Khi người học đã đọc phần chữa (gửi bài tiếp theo, hoặc nói đã xem): xóa phần chữa đó khỏi file, chỉ giữ đề đang chờ làm (nếu có).
- Khi chữa từng câu bài dịch: ghi dần bài làm từng câu (kèm bản sửa) vào file dưới đề, để mở tab mới vẫn làm tiếp đúng câu đang dở.
- Ghi tiến độ dở dang vào cột Ghi chú của `progress.md` (vd "đang chờ luyện lại lần 1 Phần 2").
- Khi tiếp tục một ngày `đang học`: đọc `bai-gan-nhat.md` và Ghi chú trong `progress.md`. Nếu có phần chữa chưa đọc thì cho xem trước, rồi giao lại đúng đề đã lưu (không ra đề mới), bỏ qua các bước đã xong.
- Khi Ngày N chuyển sang `xong` thì xóa nội dung `bai-gan-nhat.md`.

## 0. Đồng bộ bản mới nhất (luôn làm TRƯỚC mọi bước, kể cả khi tiếp tục bài)
- Người học có thể học ở máy/tab khác, nên chạy `git fetch` rồi `git status -sb`.
- Nếu `master` đang sau `origin/master`: `git pull --ff-only` trước khi đọc `progress.md` / `bai-gan-nhat.md`.
- Nếu có thay đổi cục bộ chưa commit chặn việc pull: báo người học và DỪNG, không tự xóa thay đổi.
- Nếu nhánh bị lệch (diverged), hoặc có nhánh `origin/session/*` chưa merge vào master (`git branch -r --no-merged master`): làm theo `/merge-session` (gọi subagent `merger`) để gộp, rồi mới đi tiếp.
- Chỉ sau khi đã khớp bản mới nhất mới sang bước 1.

## 1. Xác định Ngày N
- Đọc `progress.md`. Nếu người học truyền số ngày thì N = số đó; nếu không, N = dòng `đang học` đầu tiên, không có thì dòng `chưa học` đầu tiên.
- Học vượt (người học muốn học ngày sau khi ngày trước đang dở ở máy khác, chưa merge): KHÔNG sửa dòng của ngày đang dở (để merge không xung đột); chỉ sửa dòng ngày học vượt và ghi chú "học trước Ngày X". Ví dụ, đề và ôn chỉ dùng các ngày đã `xong` ở máy này.
- Nếu có ngày khác N đang `đang học`: hỏi người học muốn tiếp tục ngày đó hay chuyển sang Ngày N, rồi DỪNG chờ trả lời.
- Nếu Ngày N đã `xong`: hỏi có muốn học lại không, rồi DỪNG.
- Cập nhật `progress.md`: Ngày N -> `đang học`. Báo: "Hôm nay: Ngày N - <chủ điểm>".

## 2. Khởi động (bước 1)
- Chỉ khởi động khi buổi trước kết thúc ở một NGÀY LỊCH KHÁC (người học yêu cầu, 2026-12-09). Xem ngày của commit `Day <N-1>: ...` gần nhất (`git log -1 --format=%cs --grep='^Day '`) hoặc ngày trong tên nhánh `session/<YYYY-MM-DD>-...`; nếu trùng hôm nay thì bỏ qua bước này, báo một dòng, sang bước 3.
- Gọi subagent `quizzer` với: Ngày N, chủ điểm, chế độ `warmup`.
- Đưa câu hỏi cho người học, rồi **DỪNG chờ trả lời**.
- Khi có trả lời: chữa nhanh ✅/❌ ngay ở luồng chính (ngắn gọn).
- Cập nhật `mistakes.md` cho vòng lặp ôn: câu ôn một lỗi cũ mà vẫn sai -> tăng Số lần, Lần cuối = `Ngày N`; sai kiểu mới -> thêm dòng. Câu đúng thì không sửa.
- Nếu câu ôn một chủ điểm yếu (điểm < 7) giờ đã đúng hết: ghi thêm "đã ôn đạt Ngày N" vào Ghi chú ngày đó trong `progress.md`.

## 3. Học bài (bước 2)
- Gọi subagent `tutor` với: Ngày N, chủ điểm. Trình bày bài giảng.
- Mời người học hỏi lại nếu chưa rõ; trả lời ngắn rồi sang bước 4 khi người học sẵn sàng.

## 4. Bài luyện (bước 3, 4)
- Gọi subagent `quizzer` với: Ngày N, chủ điểm, chế độ `practice`.
- Giao **Phần 1 (câu kiểm tra hiểu)** trước. **DỪNG chờ bài.** Ghi nhớ nguyên văn đề để chuyển cho `reviewer`.
- Chữa Phần 1 (bước 5), rồi mới giao **Phần 2 (đoạn văn tiếng Việt để dịch sang tiếng Anh + bảng 5 động từ mới)**. **DỪNG chờ bài.**

## 5. Chữa bài (bước 5, 6)
- Mỗi lần người học gửi một phần: gọi subagent `reviewer` với Ngày N, chủ điểm, nguyên văn đề phần đó và nguyên văn bài làm; dặn `reviewer` trích đề gốc phía trên mỗi câu chữa.
- Trình bày kết quả chữa bài cho người học (đề gốc ở trên mỗi câu).
- Nếu `reviewer` kết luận `Cần luyện thêm` (điểm < 7/10): hỏi người học có muốn luyện lại không trước khi ra đề (theo quy tắc 7 trong `CLAUDE.md`). Nếu đồng ý, gọi `quizzer` chế độ `remedial` với Ngày N, chủ điểm, danh sách điểm yếu. Giao đề, **DỪNG chờ bài**, rồi chữa bằng `reviewer` như trên (báo là bài remedial).
- Luyện lại tối đa 2 vòng mỗi phần. Sau 2 vòng vẫn chưa đạt, hoặc người học muốn bỏ qua: đi tiếp, chủ điểm sẽ được ôn lại ở warmup các ngày sau.
- Chỉ sang bước 6 khi đã chữa xong cả hai phần.

## 6. Cập nhật tiến độ
- Sửa `progress.md`: Ngày N -> `xong`, ghi chú ngắn theo mẫu `Điểm: x/10 (P1 a, P2 b); chú ý: <1 lỗi>`. Dùng điểm lần đầu, ghi thêm "luyện lại: đạt/chưa đạt" nếu có. `quizzer` dựa vào điểm này để chọn chủ điểm yếu cho warmup.

## 7. Tóm tắt cuối buổi
- Lỗi mới / lỗi lặp lại, từ vựng mới (theo báo cáo của `reviewer`).
- Gợi ý ngày kế tiếp: Ngày N+1 - <chủ điểm>, và một lỗi nên để ý.
