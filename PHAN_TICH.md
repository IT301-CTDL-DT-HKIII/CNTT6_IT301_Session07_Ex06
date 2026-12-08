# Phân tích lỗi: tính năng "Phát ngay"

## 1. Vì sao số bài thành 5 sau lần gọi đầu? Thiếu dòng lệnh nào?

Dòng lệnh playlist.add_first(code) đã tự động tăng playlist.size thêm 1 (self.size += 1). Khi gỡ node ZM003 ra khỏi giữa danh sách (prev.next = prev.next.next), code cũ đã thiếu dòng giảm size đi 1 (playlist.size -= 1) để bù lại phần tử vừa gỡ, nên tổng số bài bị tăng từ 4 lên 5.

## 2. Lần gọi thứ hai: tail trỏ tới node nào sau khi gỡ? Lệnh cần thêm

Sau khi gỡ node cuối ZM004 bằng lệnh prev.next = prev.next.next (khi đó prev đang là ZM002 và prev.next trở thành None), thuộc tính playlist.tail vẫn trỏ tới node ZM004 đã bị tách khỏi chuỗi chính. Cần thêm kiểm tra ngay sau khi gỡ: nếu node vừa gỡ là playlist.tail (hoặc prev.next is None) thì cập nhật playlist.tail = prev.

## 3. Lần gọi thứ ba: vì sao có hai bài ZM004?

Vòng lặp while bắt đầu từ prev = playlist.head và chỉ kiểm tra prev.next.value == code, tức là bỏ qua node đầu tiên playlist.head. Khi ZM004 đang nằm ở đầu danh sách, vòng while duyệt hết phần sau mà không thấy ZM004, không gỡ được node cũ nào, rồi vẫn chạy tiếp playlist.add_first("ZM004") nên tạo thêm một bản sao ZM004 nữa ở đầu danh sách.

## 4. Lần gọi với ZM999: vì sao bài vẫn được thêm và hàm trả True?

Khi tìm ZM999 không có trong danh sách, vòng lặp while chạy hết các node cho đến khi prev.next is None rồi tự thoát bình thường mà không vào nhánh if. Do không có câu lệnh kiểm tra xem đã tìm thấy hay chưa để dừng sớm và trả về False, chương trình vẫn chạy tiếp xuống hai dòng cuối là playlist.add_first("ZM999") và return True.

## 5. Vì sao ZM005 không xuất hiện?

Do ở lần gọi thứ hai (gỡ ZM004 ở cuối), playlist.tail không được cập nhật lùi về ZM002 mà vẫn trỏ tới node ZM004 cũ đã bị ngắt kết nối khỏi chuỗi nối từ head. Khi gọi playlist.add_last("ZM005"), hàm này gắn ZM005 vào sau playlist.tail (tức gắn sau node ZM004 bị cô lập đó), nên khi duyệt từ playlist.head đi qua ZM002 -> None sẽ không bao giờ đi tới được ZM005.

## 6. Vì sao danh sách rỗng báo AttributeError?

Với danh sách mới tạo chưa có bài nào, playlist.head đang là None. Khi gán prev = playlist.head thì prev cũng là None, nên ở điều kiện while prev.next is not None, Python cố truy cập thuộc tính .next của giá trị None và phát sinh lỗi AttributeError: 'NoneType' object has no attribute 'next'.

## 7. Các trường hợp play_now phải kiểm tra và giá trị trả về

| Trường hợp | Việc cần làm | Trả về |
|---|---|---|
| Danh sách rỗng | Kiểm tra playlist.head is None, không làm gì cả | False |
| Bài đã ở đầu | Kiểm tra playlist.head.value == code, giữ nguyên danh sách | True |
| Bài ở giữa | Gỡ node khỏi giữa (prev.next = target.next), giảm size đi 1 rồi gọi add_first(code) | True |
| Bài ở cuối | Gỡ node cuối, cập nhật playlist.tail = prev, giảm size đi 1 rồi gọi add_first(code) | True |
| Không có bài | Duyệt hết vòng while không thấy thì dừng, không thêm node mới | False |

## 8. Big-O thời gian của play_now và lý do

Big-O thời gian của play_now là O(n), với n là số bài trong danh sách phát. Phần quyết định chi phí là vòng lặp while duyệt tuần tự từ head qua từng node để tìm bài có mã code (trường hợp xấu nhất bài nằm ở cuối hoặc không có trong danh sách phải đi qua cả n node); các thao tác nối lại con trỏ, cập nhật tail và add_first(code) đều chỉ tốn O(1).
