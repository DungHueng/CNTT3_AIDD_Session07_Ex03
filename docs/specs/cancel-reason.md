# Spec: Ghi lý do khi hủy lịch

## Vấn đề
Lễ tân không biết vì sao một lịch bị hủy.

## Phạm vi
- Làm: nhập lý do khi hủy lịch ở màn "Lịch của tôi"; lưu cùng lịch đã hủy.
- Không làm: sửa lý do sau khi hủy; màn xem lịch đã hủy; gửi thông báo.

## Hành vi
1. Bấm "Hủy lịch": thẻ lịch hiện ô "Lý do hủy" cùng hai nút "Chắc chắn hủy" và "Giữ lại".
2. Bấm "Chắc chắn hủy":
   - Lý do bắt buộc, dài từ 5 đến 200 ký tự, không tính dấu cách ở hai đầu.
   - Hợp lệ: ghi `cancelled_at` và lý do vào dòng lịch; lịch không còn hiện và không giữ chỗ.
   - Không hợp lệ: lịch giữ nguyên, báo rõ sai gì bằng tiếng Việt, cho sửa lại lý do.
3. Bấm "Giữ lại": đóng ô lý do, không có gì thay đổi.

## Trường hợp biên

| STT | Cho trước | Khi | Thì | Kết quả thử |
| --- | --- | --- | --- | --- |
| 1 | Lịch "Họp nhóm tuần" đang đặt, ô lý do để trống | bấm Chắc chắn hủy | lịch còn nguyên, báo lỗi bắt buộc nhập lý do, ít nhất 5 ký tự | Đạt: lịch còn nguyên, báo "Vui lòng nhập lý do hủy, ít nhất 5 ký tự" |
| 2 | Lịch "Họp nhóm tuần" đang đặt, ô lý do chỉ có 10 dấu cách | bấm Chắc chắn hủy | lịch còn nguyên, báo lỗi như trường hợp để trống | Đạt: lịch còn nguyên, báo "Vui lòng nhập lý do hủy, ít nhất 5 ký tự" |
| 3 | Lịch "Họp nhóm tuần" đang đặt, lý do là "Nghỉ" (4 ký tự) kèm 3 dấu cách ở mỗi đầu | bấm Chắc chắn hủy | lịch còn nguyên, báo lỗi lý do cần ít nhất 5 ký tự | Đạt: lịch còn nguyên, báo "Lý do hủy cần ít nhất 5 ký tự" |
| 4 | Lịch "Họp nhóm tuần" đang đặt, lý do là "Trùng" (đúng 5 ký tự) | bấm Chắc chắn hủy | lịch được hủy, lý do được lưu | Đạt: lịch được hủy, đã lưu "Trùng" |
| 5 | Lịch "Họp nhóm tuần" đang đặt, lý do là 200 chữ "a" liền nhau | bấm Chắc chắn hủy | lịch được hủy, lưu đủ 200 ký tự | Đạt: lịch được hủy, đã lưu đủ 200 ký tự |
| 6 | Lịch "Họp nhóm tuần" đang đặt, lý do là 201 chữ "a" liền nhau | bấm Chắc chắn hủy | lịch còn nguyên, báo lỗi lý do dài nhất 200 ký tự | Đạt: lịch còn nguyên, báo "Lý do hủy dài nhất 200 ký tự" |

## Tiêu chí nghiệm thu

| STT | Cho trước | Khi | Thì | Kết quả thử |
| --- | --- | --- | --- | --- |
| 1 | Lịch "Họp nhóm tuần" đang đặt | bấm Hủy lịch | hiện ô nhập lý do cùng nút Chắc chắn hủy và Giữ lại; lịch chưa bị hủy | Đạt: hiện ô lý do và hai nút, lịch vẫn đang đặt |
| 2 | Lịch "Họp nhóm tuần" đang đặt | bấm Hủy lịch, nhập "Khách dời lịch" rồi bấm Giữ lại | lịch còn nguyên, không lưu lý do | Đạt: lịch còn nguyên, không lưu lý do |
| 3 | Lịch "Họp nhóm tuần" đang đặt | bấm Hủy lịch, nhập "Khách dời lịch" rồi bấm Chắc chắn hủy | lịch biến mất khỏi "Lịch của tôi"; dòng lịch vẫn còn trong cơ sở dữ liệu, có `cancelled_at` và lý do "Khách dời lịch" | Đạt: lịch biến mất khỏi màn hình, dòng lịch còn trong cơ sở dữ liệu với đủ `cancelled_at` và lý do |
| 4 | Lịch "Họp nhóm tuần" vừa được hủy | đặt lại đúng phòng, ngày và giờ đó | đặt được, không báo trùng lịch | Đạt: báo "Đã đặt phòng" |
| 5 | Vừa bị báo lỗi vì lý do không hợp lệ | sửa lý do thành "Khách dời lịch" rồi bấm Chắc chắn hủy | lịch được hủy, lý do mới được lưu | Đạt: lịch được hủy, đã lưu "Khách dời lịch" |
