# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?

Sau play\_first(), current ở node ZM001; sau next\_song(), current ở node ZM002.

* Hàm prev\_song() hiện tại đang dời current theo liên kết next (self.current = self.current.next) nên nhảy tiếp tới ZM003 thay vì lùi về ZM001.

## 2. Dòng lệnh cần sửa trong prev_song

Sửa dòng self.current = self.current.next thành self.current = self.current.prev

## 3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?

Ở lần bấm thứ hai, current đang ở bài cuối ZM003 nên ZM003.next là None. Sau lệnh gán, current trở thành None.

Dòng return tiếp theo truy cập self.current.value (tức None.value) nên ném lỗi AttributeError: NoneType object has no attribute value.

## 4. Vì sao phải kiểm tra biên trước khi dời current?

Nếu dời trước rồi mới kiểm tra, khi vượt biên thì current đã bị ghi đè thành None, trình phát mất dấu hoàn toàn node bài hát đang phát trước đó. Kiểm tra biên trước giúp giữ nguyên current ở bài hiện tại.

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng current

Đang ở bài cuối: self.current.next is None

Đang ở bài đầu: self.current.prev is None

## 6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?

Khi trình phát mới mở, current có giá trị là None.

Gọi next\_song() ở mã hiện tại báo lỗi AttributeError: NoneType object has no attribute next ngay tại dòng self.current = self.current.next.

## 7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?

Khi danh sách trống, self.head là None nên self.current nhận giá trị None và dòng return gọi self.current.value gây lỗi AttributeError.

Cách sửa: kiểm tra if self.head is None: return "Danh sách phát đang trống." trước khi gán self.current.

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?

Với danh sách liên kết đôi, mỗi lần bấm nút chỉ tốn 1 bước duy nhất — độ phức tạp O(1) — bất kể danh sách có 3 hay 3.000 bài, vì mỗi node giữ sẵn con trỏ prev và next.

Nếu dùng danh sách liên kết đơn (không có prev), nút "Bài trước" phải duyệt lại từ head đến node ngay trước current nên tốn tới n - 1 bước trong trường hợp xấu nhất — độ phức tạp O(n).

## Bảng trạng thái (nên điền)


| Thao tác            | current trước | current sau | Thông báo trả về                          |
| -------------------- | --------------- | ----------- | --------------------------------------------- |
| play_first()         | None            | ZM001       | Đang phát: ZM001                            |
| next_song()          | ZM001           | ZM002       | Đang phát: ZM002                            |
| prev_song()          | ZM002           | ZM001       | Đang phát: ZM001                            |
| prev_song()          | ZM001           | ZM001       | Đã ở bài đầu, không thể lùi.         |
| next_song() ở ZM003 | ZM003           | ZM003       | Đã ở bài cuối, không thể chuyển tiếp |
