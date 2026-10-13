# DIY EAF Downloads

Trang tải firmware, ASCOM driver và hướng dẫn sử dụng cho DIY EAF.

## Tải xuống

- [ASCOM Driver 1.29.8](./DIY-EAF-ASCOM-Setup-1.29.8.exe)
- [Hướng dẫn sử dụng tiếng Việt](./USER_GUIDE_VI.md)

## Firmware hiện tại

- [Firmware AutoFocus 1.3.20 OTA payload](./AutoFocus-1.3.20-ota.bin)
- [Firmware AutoFocus 1.3.20 merged image](./AutoFocus-1.3.20-merged.bin)

Firmware `1.3.20` điều chỉnh dòng motor qua UART và hiệu chuẩn đúng điện trở sense **R100 (`0,10 Ω`)** của TMC2208 đang dùng. Thanh trượt `Motor current (RMS)` trong Setup cho phép đặt `200–800 mA`, mặc định `400 mA`. Chỉ khi bấm `Save & Apply` mới gửi dòng mới và lưu vào box; không cần mở box hoặc chỉnh núm VREF. Trong chế độ này VREF không còn quyết định dòng motor.

Cài driver `1.29.8`, sau đó dùng `Firmware Update...` trong Setup để cập nhật box lên `1.3.20`. Driver tự đọc manifest và tải OTA khi có bản mới hơn. Firmware `1.3.19` trước đó giả định R110 nên dòng danh nghĩa trên module R100 cao hơn số firmware tính khoảng `7,7%`; `1.3.20` sửa hệ số này, không mở rộng giới hạn thanh trượt. Mức dòng đã lưu, vị trí, Maximum position, microstep, Speed, Top-speed delay và cờ cổng phụ được giữ lại. Box chưa có cấu hình dòng dùng mặc định `400 mA`.

`RMS_EST` trong log là dòng danh nghĩa tính từ thanh ghi và điện trở sense, không phải số đo thực tế. Dòng còn phụ thuộc dung sai linh kiện, điện áp nguồn và tốc độ/tải. Với R100, mức `400 mA` tương ứng khoảng `398 mA RMS`, mức `800 mA` khoảng `795 mA RMS` danh nghĩa do các nấc thanh ghi. Giới hạn `800 mA` không đảm bảo mọi cáp/cổng USB 5 V cấp đủ dòng hoặc mọi box tản nhiệt tốt. Bắt đầu ở `400 mA`, chỉ tăng từng mức khi cần, kiểm tra điện áp VM lúc chạy có tải và nhiệt motor/TMC ở nhiều tốc độ. Nếu nóng bất thường hoặc motor kêu nhưng không quay, dừng và kiểm tra nguồn/cơ khí; không tự vặn VREF.

Driver `1.29.8` lưu thêm dòng đã chọn vào ASCOM Profile để mở Setup là thấy bản nhớ trên PC. Khi kết nối, dòng trong box vẫn là nguồn dữ liệu chính; giá trị nhớ không tự ghi đè box nếu người dùng chưa chỉnh thanh trượt. `Save & Apply` bị khóa khi chưa có thay đổi hoặc khi chỉnh rồi trả về giá trị ban đầu. `Reverse logical direction` áp dụng cả Manual Control; nút Set Position đã căn thẳng mép phải với hai nút bên dưới.

Điều khiển núm xoay HBX/EC16 giữ nguyên từ bản `1.3.15` đã thử trên box:

- Chỉnh từng nấc riêng lẻ: motor đi `100 UI step/nấc` ở tốc độ `Normal`, rồi dừng. Quãng đi không đổi khi chọn microstep `1/8`, `1/16` hoặc `1/32`.
- Có nấc tiếp theo cùng chiều trong vòng `0,5 giây`: chuyển sang quay liên tục, bắt đầu ở `Slowest`. Xoay nhanh nhiều nấc sẽ tăng dần đến `Fastest`.
- Mỗi `10` nấc nhanh sau nấc đầu tăng một mức; khoảng `40` nấc nhanh sau nấc đầu đạt `Fastest`. Với cùng nhịp xoay, thời gian tăng tốc dài gấp đôi bản `1.3.13`. Tốc độ tối đa vẫn dùng đúng `Top-speed delay` đã cấu hình.
- Khi quay liên tục, giữ tốc độ qua nhịp nghỉ lấy lại tay dưới `1,5 giây`. Hết `1,5 giây` không có tín hiệu xoay thì motor dừng và lần xoay sau bắt đầu bằng nấc chỉnh tinh.

Lưu ý: trong chế độ quay liên tục, motor có thể quay thêm tối đa `1,5 giây` sau khi ngừng xoay núm. Luôn quan sát cơ cấu và tránh chạm giới hạn cơ khí. Muốn trở lại chỉnh từng nấc, chờ motor dừng rồi xoay các nấc cách nhau hơn `0,5 giây`.

Bản này giữ hệ tọa độ `3200 UI step/vòng motor`, nội suy MicroPlyer và StealthChop chạy êm. HBX không thay đổi Speed đã lưu trong Setup và không can thiệp khi host đang di chuyển, calibration hoặc OTA.

Box cũ không có cổng 3,5 mm tự mặc định tắt HBX khi cập nhật, người dùng không cần cấu hình. Box có cổng được nhà sản xuất bật sẵn; OTA giữ nguyên cờ này. Cảm biến nhiệt DS18B20 chưa được hỗ trợ trong bản này.

## Firmware cũ

- [Firmware AutoFocus 1.2.10 OTA payload](./AutoFocus-1.2.10-ota.bin)
- [Firmware AutoFocus 1.2.10 merged image](./AutoFocus-1.2.10-merged.bin)

Ghi chú:

- File `*-ota.bin` là application binary dùng cho Serial OTA.
- File `*-merged.bin` là ảnh flash đầy đủ 4 MB, dùng cho flash thủ công hoặc recovery.
- Người dùng cập nhật firmware qua nút `Firmware Update...` trong Setup; driver tự tải bản mới từ manifest, không cần chọn file `.bin` thủ công.
- Nút này cập nhật firmware của box. ASCOM driver vẫn được cài bằng file `.exe` riêng.

## Cài đặt

Vui lòng đọc hướng dẫn sử dụng trước khi cập nhật firmware hoặc cài đặt driver.
