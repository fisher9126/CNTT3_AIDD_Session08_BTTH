# So sánh plan tự viết và plan của agent

Mức AI: AI-0 (tự viết, không nhờ AI). Phần Nâng cao.

Lấy số bằng lệnh `node check.mjs compare-plans <repo>` (đứng ở thư mục chứa `check.mjs`), chép đúng số vào bảng.

## 1. Bảng số liệu

| Tiêu chí | Plan tự viết | Plan của agent |
|---|---|---|
| Số task | 3 | 4 |
| Task có lệnh kiểm và kết quả mong đợi | 3 | 4 |
| Task kiểm mơ hồ hoặc không có lệnh kiểm | 0 | 0 |
| Tham chiếu tới task chưa làm (sai thứ tự) | 0 | 0 |
| Tiêu chí của spec có lệnh kiểm trong plan | 10/20 | 20/20 |
| Số dòng của plan | 52 | 77 |

## 2. Từng điểm khác nhau

Mỗi điểm khác một dòng (ít nhất 2 dòng): plan nào tốt hơn ở điểm đó, dẫn tên task cụ thể.

| Điểm khác (tiêu chí, tự viết, agent) | Task cụ thể | Giải thích |
|---|---|---|
| Tách nhỏ bước kiểm tra tham số vs gộp chung | Tự viết: `Task 2`; Agent: `Task 2` và `Task 3` | Plan của agent tách riêng việc kiểm tra hợp lệ tham số (`Task 2`) khỏi việc lọc kết hợp (`Task 3`), giúp kiểm lỗi `400 INVALID_QUERY` độc lập trước khi viết logic lọc. |
| Độ phủ tiêu chí của spec trong lệnh kiểm (10/20 vs 20/20) | Tự viết: `Task 2`; Agent: `Task 2` và `Task 3` | Plan tự viết chỉ kiểm 3 lệnh đại diện trong `Task 2`, bỏ qua nhiều trường hợp biên như chữ `đ` (`q=duyet`), `q=`, `assignee_id=99`, `due_from > due_to`, nên chỉ đạt 10/20 so với 20/20 của agent. |
| Độ gọn của tài liệu (52 dòng vs 77 dòng) | Tự viết: `Task 1`–`Task 3`; Agent: `Task 1`–`Task 4` | Plan tự viết ngắn gọn hơn (52 dòng) và đọc lướt nhanh hơn, nhưng đánh đổi bằng việc thiếu các lệnh kiểm chi tiết cho từng trường hợp biên. |

## 3. Kết luận

Từ 3 đến 5 câu, mỗi câu một gạch đầu dòng và dẫn ít nhất một con số trong bảng mục 1. Có một câu nói lần sau mình tự viết plan sẽ làm khác điều gì.

- Cả hai plan đều có 0 task kiểm mơ hồ và 0 tham chiếu sai thứ tự phụ thuộc, nhưng plan của agent chia thành 4 task thay vì 3 task như plan tự viết.
- Plan của agent đạt độ phủ 20/20 tiêu chí của spec, cao gấp đôi mức 10/20 của plan tự viết nhờ kiểm từng nhóm lỗi và từng trường hợp biên riêng biệt.
- Plan tự viết ngắn hơn (52 dòng so với 77 dòng), nhưng việc gộp kiểm tra hợp lệ và lọc dữ liệu vào một task khiến bước `Run:` không bao phủ hết các trường hợp biên.
- Lần sau tự viết plan, mình sẽ tách riêng phần validate đầu vào khỏi phần xử lý nghiệp vụ và liệt kê đủ các lệnh `try-request.js` cho từng trường hợp biên trong spec.
