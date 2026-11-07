# Hướng dẫn sử dụng Viet DIY Focuser

Tài liệu này dành cho người dùng cuối. Nếu chỉ dùng focuser với NINA/ASCOM, bạn không cần quan tâm phần build driver hay code firmware.

Phiên bản khuyến nghị:

- Firmware: `1.3.24`
- Driver ASCOM: `1.29.13`
- Tên thiết bị trong ASCOM Chooser: `Viet DIY Focuser`

Firmware `1.3.24` sửa nguồn ngắt nhịp STEP gây tiếng gõ giữa hành trình bằng bộ phát xung timer, vẫn giữ checkpoint vị trí để khôi phục sau gián đoạn. Giữ các tính năng vị trí lẻ ở `1/8`, độ nhạy HBX và chiều núm đã có. Driver `1.29.13` sửa Manual Control khi giới hạn Setup lệch với box và tránh báo nhầm lỗi Position thành Stop failed. OTA giữ nguyên cấu hình đã lưu, không yêu cầu đổi phần cứng hoặc tăng dòng motor.

Giữ cơ chế chỉnh dòng UART cho TMC2208 R100: `200–800 mA RMS`, mặc định `400 mA`, không cần chỉnh VREF. OTA giữ cấu hình đã lưu; StealthChop và nội suy vẫn được bật. Nếu motor nóng bất thường hoặc kêu nhưng không quay, dừng và liên hệ người cung cấp.

## 1. Cài đặt

### 1.1. Cài ASCOM Platform

Cài ASCOM Platform trước nếu máy chưa có.

### 1.2. Cài driver Viet DIY Focuser

Chạy file cài:

```text
DIY-EAF-ASCOM-Setup-1.29.13.exe
```

Sau khi cài xong, trong ASCOM Chooser sẽ có thiết bị:

```text
Viet DIY Focuser
```

### 1.3. Cập nhật driver và firmware

Đây là hai phần cập nhật riêng:

- Driver trên máy tính: thoát NINA và các ứng dụng đang dùng focuser, rồi chạy bộ cài `.exe` mới.
- Firmware trong box: dùng `Firmware Update...` trong Setup. Cửa sổ tự kiểm tra bản mới và tải file OTA; chỉ cho cập nhật nếu bản phát hành mới hơn bản đang dùng. Nếu đã cùng phiên bản, trạng thái `Up to Date` hiện màu xanh và nút cập nhật bị khóa.

Cài driver `1.29.13` trước, sau đó cập nhật firmware lên `1.3.24` nếu box còn chạy bản cũ. Giữ USB và nguồn trong suốt quá trình, không cắm/rút HBX lúc cập nhật. Khi báo đã tải xong firmware, chờ box khởi động lại rồi kết nối lại với NINA. Nút Firmware Update không tự cài driver `.exe`.

## 2. Kết nối với NINA

1. Cắm dây USB từ máy tính vào EAF.
2. Mở NINA.
3. Vào phần Equipment / Focuser.
4. Chọn driver:

```text
Viet DIY Focuser
```

5. Bấm nút cấu hình / Setup.

## 3. Màn hình Setup

Các mục chính:

- `COM port`: chọn cổng COM của EAF.
- `Auto-detect DIY EAF`: tự tìm thiết bị nếu không biết COM.
- `Maximum position`: hành trình tối đa của focuser theo đơn vị UI step.
- `Speed`: tốc độ chạy focuser.
- `Motor current (RMS)`: thanh trượt đặt dòng motor, từ `200` đến `800 mA`, mặc định `400 mA`.
- `HBX fine step`: quãng đi mỗi nấc núm HBX, nhập số chẵn từ `2` đến `1000 UI step`, mặc định `100`; đồng thời điều chỉnh tốc độ quay liên tục theo tỷ lệ.
- `Motor tuning (advanced)`: tùy chỉnh motor nâng cao.
- `Reverse logical direction`: đảo chiều logic nếu chiều trong NINA bị ngược.
- `Hold motor when idle (~25%)`: giữ motor sau khi dừng bằng khoảng 25% dòng chạy.
- `Set current position`: đặt vị trí hiện tại thành một giá trị logic.
- `Calibrate Maximum Travel`: đo hành trình tối đa.
- `Manual Control`: điều khiển tay để focus thô.
- `Save & Apply`: lưu và áp dụng cấu hình.

Nếu không thay đổi cấu hình, `Save & Apply` bị khóa. Đổi một giá trị sẽ mở nút; trả tất cả về giá trị ban đầu sẽ khóa lại. Dùng `Cancel` hoặc nút đóng cửa sổ nếu không cần lưu.

Setup hiện bản cấu hình đã lưu trong ASCOM Profile trên PC. Dòng motor và HBX được nhớ sau lần `Save & Apply`; nếu chưa có bản nhớ thì mặc định là `400 mA` và `100 UI step/nấc`. Khi kết nối, driver đọc cấu hình thực trong box và đồng bộ các giá trị bạn chưa chỉnh. Bản nhớ trên PC không phải phép đo dòng và không tự ghi đè cấu hình trong box. `HBX fine step` không bật cổng phụ cho box không có HBX; khi xác định box không hỗ trợ hoặc chưa bật cổng, mục này bị khóa.

## 4. Thiết lập lần đầu

Làm theo thứ tự này:

1. Xoay núm focus của kính về gần điểm trong cùng. (Mặc định : xoay cùng chiều kim đồng hồ)
2. Lắp EAF vào núm focus.
3. Mở Setup của `Viet DIY Focuser`.
4. Chọn đúng COM hoặc tick `Auto-detect DIY EAF`.
5. Ở `Set current position`, nhập:

```text
0
```

6. Bấm `Set Position`.

Lúc này vị trí hiện tại được coi là điểm zero.

## 5. Calibrate Maximum Travel

Chức năng này dùng để đo hành trình focus tối đa.

1. Bấm `Calibrate Maximum Travel`.
2. Đảm bảo focuser đang ở điểm zero hoặc gần zero.
3. Bấm `Set Zero`.
4. Giữ nút `Hold to Move Out`.
5. Quan sát cơ khí khi focuser chạy ra ngoài.
6. Nhả nút trước khi chạm hard stop.
7. Khi thấy giá trị `Current travel` phù hợp, bấm `Use Current as Maximum`.

Khuyến nghị: không nên lấy sát điểm kẹt cơ khí. Nên giảm nhẹ Maximum position để tránh motor đẩy tới hard stop.

Ví dụ:

- Nếu đo được 130000 step, có thể đặt Maximum position khoảng 128000.

## 6. Maximum position và UI step

Với cấu hình mặc định hiện tại:

```text
1 vòng motor / núm focus = 3200 UI step
```

Ví dụ:

| Hành trình focus | Maximum position gợi ý |
| --- | ---: |
| 10 vòng | 32000 |
| 20 vòng | 64000 |
| 40 vòng | 128000 |

Lưu ý: đây là giá trị cho direct-drive, tức motor nối trực tiếp với núm focus. Nếu dùng pulley, dây curoa hoặc hộp số thì số step mỗi vòng núm focus sẽ thay đổi.

## 7. Microsteps

Trong `Motor tuning (advanced)`, có thể chọn:

- `1/8`
- `1/16`
- `1/32`

Người dùng bình thường không cần chỉnh mục này thường xuyên.

Với firmware hiện tại, đổi microstep không làm thay đổi hệ tọa độ mà NINA nhìn thấy:

```text
Position vẫn giữ nguyên
Maximum position vẫn giữ nguyên
NINA vẫn dùng như cũ
```

Microstep chỉ làm motor chạy mịn hơn hoặc thô hơn ở bên trong. TMC2208 còn tự nội suy dòng pha lên 1/256 microstep để giảm rung; nội suy không đổi số xung, vị trí, hành trình hoặc thời gian di chuyển mà người dùng nhìn thấy.

Ở `1/8`, một xung vật lý đi được `2 UI step`. Khi yêu cầu vị trí lẻ như `1001`, firmware đến vị trí vật lý gần nhất và báo hoàn tất ở đúng `1001` trên UI; sai số cơ khí do làm tròn tối đa `1 UI step`. Đây không phải thêm một xung vật lý nửa bước, và gửi lại cùng đích không tích lũy sai số. Bạn vẫn có thể dùng các đích lẻ bình thường, không bị kẹt chờ Move hoàn tất.

Khuyến nghị:

- Dùng mặc định nếu focuser đã chạy ổn.
- Dùng `1/32` nếu muốn motor mịn hơn.
- Nếu motor yếu, kêu hoặc chạy không ổn, thử giảm về `1/16` hoặc tăng `Top-speed delay`.

## 8. Dòng motor, Speed và Top-speed delay

### Motor current (RMS)

Thanh trượt này đặt dòng chạy motor qua UART của TMC2208:

- Phạm vi: `200–800 mA RMS`; mặc định `400 mA`.
- Kéo thanh trượt chỉ đổi giá trị hiển thị; bấm `Save & Apply` mới áp dụng và lưu trong box.
- Mức đã lưu vẫn được giữ khi ngắt nguồn hoặc cập nhật OTA.
- VREF không còn quyết định dòng trong chế độ này; không cần tự vặn núm trên module.
- Mức RMS là giá trị đặt. Thanh ghi có các nấc và dòng thực còn phụ thuộc linh kiện, nguồn, tốc độ và tải.

Nếu tải focus thiếu lực, bắt đầu ở `400 mA` rồi thử tăng từng mức nhỏ, chẳng hạn `500` rồi `600 mA`. Dòng cao hơn làm tăng yêu cầu nguồn và nhiệt motor/TMC. Không coi mức tối đa `800 mA` là an toàn cho mọi nguồn USB hoặc mọi tải; cần kiểm tra cả điện áp VM khi chạy và nhiệt khi dùng lâu. Nếu motor kêu nhưng không quay hoặc nóng bất thường, dừng và kiểm tra nguồn/cơ khí trước khi tăng tiếp dòng.

### Speed

`Speed` là tốc độ sử dụng thông thường.

Khuyến nghị:

- `Slow` hoặc `Normal` cho focus tinh.
- `Fast` hoặc `Fastest` khi cần chạy nhanh.

### Top-speed delay

Mục này nằm trong `Motor tuning (advanced)`.

- Số nhỏ hơn: motor chạy nhanh hơn.
- Số lớn hơn: motor chạy chậm hơn, dễ ổn định hơn.

Giá trị khuyến nghị:

```text
500 - 1000 us
```

Nếu motor kêu, giật hoặc mất bước, hãy tăng giá trị này.

## 9. Manual Control

`Manual Control` dùng để focus thô nhanh hơn thao tác nút trong NINA.

Trong cửa sổ Manual Control:

- `Manual speed`: chọn tốc độ chạy tay tạm thời.
  - `Slowest`
  - `Slow`
  - `Normal`
  - `Fast`
  - `Fastest`
- `Hold to Move In`: giữ để chạy vào trong.
- `Hold to Move Out`: giữ để chạy ra ngoài.

Motor chỉ chạy khi giữ nút. Nhả nút để dừng.

Tốc độ trong Manual Control chỉ có tác dụng tạm thời trong cửa sổ này. Nó không lưu vào setup và không ghi đè tốc độ chính của focuser.

Manual Control mặc định mở ở mức `Slowest` để tránh motor bị stall hoặc chạy quá tay. Chỉ tăng lên `Normal`, `Fast` hoặc `Fastest` khi đã chắc chắn motor quay ổn dưới tải.

Driver `1.29.13` hiển thị cả `ASCOM max` và `box max`. Nếu hai giới hạn khác nhau, chỉ cho di chuyển theo chiều về zero của box; chiều ra ngoài tạm khóa, kể cả khi bật Reverse. Không có một Maximum cố định chung cho mọi sản phẩm. Xác nhận hành trình đúng của box đang dùng, đưa về vị trí thích hợp (nên về zero trước khi giảm Maximum nếu đang ở ngoài vùng muốn đặt), đóng Manual rồi Save & Apply giới hạn đã chọn. Khi phát hiện lệch, Save & Apply được bật để đồng bộ dù con số trên Setup chưa thay đổi. Không tự nâng giới hạn chỉ để bỏ cảnh báo.

Nếu Halt đã thành công nhưng đọc Position lỗi, thông báo sẽ nói motor đã dừng và lỗi đọc vị trí riêng; không báo nhầm Stop failed.

Luôn quan sát focuser khi chạy tay. Không giữ nút đến khi cơ khí chạm hard stop.

### Núm xoay HBX/EC16

Chỉ áp dụng cho box có cổng HBX đã được nhà sản xuất bật sẵn. Box cũ không có cổng vẫn mặc định tắt sau OTA; người dùng không cần cấu hình thêm. Cảm biến nhiệt chưa được hỗ trợ.

Trong Setup, chỉnh `HBX fine step` rồi bấm `Save & Apply`:

- Nhập số chẵn `2–1000 UI step/nấc`; mặc định `100`.
- Kính hành trình ngắn có thể bắt đầu với `10` hoặc `20`, rồi tăng/giảm theo trải nghiệm. Đây chỉ là mức thử, không thay thế việc quan sát giới hạn hành trình.
- Chỉ thay đổi HBX cũng bật nút Save, kể cả nhập bằng bàn phím trước khi chuyển sang mục khác.
- Giá trị được lưu trong box; PC nhớ lại để hiển thị khi mở Setup chưa kết nối. Khi kết nối, cấu hình trong box là dữ liệu chính.

Cách dùng:

- Xoay từng nấc riêng lẻ: motor đi đúng quãng đã đặt ở tốc độ `Normal`, rồi dừng. Quãng đi không đổi theo microstep.
- Xoay tiếp cùng chiều trong vòng `0,5 giây`: chuyển sang quay liên tục; xoay nhanh nhiều nấc sẽ tăng dần mức tốc độ. Khoảng `40` nấc nhanh sau nấc đầu đạt mức yêu cầu `Fastest`.
- Tốc độ quay liên tục tự thay đổi theo tỷ lệ `HBX fine step / 100`, không vượt trần `Fastest` theo Top-speed delay. Giảm từ `100` xuống `20` thì quãng mỗi nấc còn `1/5`, tốc độ yêu cầu khi quay liên tục cũng còn khoảng `1/5`. Không có mục Coarse Step riêng.
- Khi ngừng xoay liên tục, motor dừng sau khoảng `0,5 giây`. Mức tốc độ được nhớ trong `1,5 giây` để lấy lại nhịp tay; xoay lại cùng chiều trong khoảng này sẽ tăng tốc mượt lên mức đã nhớ. Nghỉ lâu hơn hoặc đảo chiều sẽ bắt đầu lại bằng nấc chỉnh tinh.

Timeout `0,5 giây` chỉ áp dụng cho quay liên tục; một nấc chỉnh tinh vẫn hoàn thành quãng đã đặt. HBX không thay đổi Speed đã lưu trong Setup, không can thiệp khi NINA đang Move, Calibration hoặc OTA. Firmware `1.3.23` đã đảo riêng chiều HBX theo cách đấu dây hiện tại; không dùng tùy chọn Reverse của NINA để đảo chiều núm HBX.

Cắm HBX trước khi cấp nguồn cho box. Tránh cắm/rút HBX khi box đang được cấp nguồn. Xem cách phục hồi COM ở phần lỗi thường gặp nếu NINA mất kết nối.

## 10. Set current position

`Set current position` chỉ đổi giá trị vị trí logic. Nó không làm motor quay.

Dùng khi:

- muốn đặt vị trí hiện tại là zero;
- muốn đồng bộ lại vị trí sau khi tháo/lắp cơ khí;
- muốn xóa cảnh báo vị trí approximate sau khi đã xác nhận vị trí thật.

Ví dụ:

```text
Set current position = 0
```

rồi bấm:

```text
Set Position
```

thì vị trí hiện tại được coi là zero.

## 11. Hold motor when idle

Nếu bật:

```text
Hold motor when idle (~25%)
```

motor sẽ được giữ nhẹ sau khi dừng, giúp tránh trượt vị trí.

Ưu điểm:

- giữ vị trí tốt hơn;
- hữu ích nếu tải focus có xu hướng tự trôi.

Nhược điểm:

- motor có thể hơi ấm;
- tiêu thụ dòng nhiều hơn.

Nếu cơ khí không bị trượt, có thể tắt.

## 12. Cảnh báo Approx position

Nếu mất nguồn khi motor đang chạy, firmware sẽ khôi phục vị trí gần nhất đã lưu và báo:

```text
Approx position
```

Điều này nghĩa là vị trí hiện tại có thể hơi lệch so với thực tế.

Bạn vẫn có thể dùng tiếp, nhưng nếu cảnh báo xuất hiện nhiều lần, nên:

1. Đưa focuser về một vị trí đã biết.
2. Dùng `Set Position`.
3. Hoặc chạy lại `Calibrate Maximum Travel`.

## 13. Lỗi thường gặp

### Không kết nối được

Kiểm tra:

- đúng COM port chưa;
- đã đóng Serial Monitor chưa;
- dây USB có ổn không;
- thiết bị có hiện trong Device Manager không;
- driver có đúng là `Viet DIY Focuser` không.

Nếu không biết COM, tick `Auto-detect DIY EAF`.

### Position đứng yên hoặc NINA báo mất kết nối sau khi cắm/rút HBX

Driver `1.29.12` giữ phiên điều khiển trong khoảng phục hồi tối đa `15 giây` nếu USB/COM gián đoạn. Khi cổng cũ trở lại và handshake hợp lệ, driver đọc lại cấu hình và tiếp tục cập nhật Position. Lệnh Move bị lỗi không được tự gửi lại; chỉ ra lệnh mới sau khi đã xác nhận kết nối và vị trí.

Nếu sau khoảng này vẫn không phục hồi, chờ cổng COM xuất hiện ổn định rồi Connect lại trên NINA. Nếu box khởi động lại trong lúc motor chạy, kiểm tra `Approx position` và xác nhận lại tọa độ khi cần. Cơ chế phục hồi phần mềm không bảo đảm ngăn được việc USB mất kết nối do nguồn hoặc tiếp xúc jack; nên cắm HBX trước khi cấp nguồn.

### Motor kêu nhưng không quay

Nguyên nhân có thể:

- nguồn không đủ;
- dòng motor quá thấp;
- tốc độ quá cao;
- cơ khí bị kẹt;

Thử:

- tăng `Top-speed delay`;
- giảm `Speed`;
- kiểm tra nguồn cấp;
- kiểm tra khớp nối cơ khí;
- nếu nguồn và cơ khí đã ổn nhưng thiếu lực, thử tăng nhẹ `Motor current (RMS)` rồi theo dõi nhiệt và điện áp khi chạy;

### Motor quay ngược

Tick:

```text
Reverse logical direction
```

sau đó bấm `Save & Apply`.

### Đổi microstep nhưng thấy NINA không đổi Maximum position

Đây là hành vi đúng.

Microstep chỉ đổi độ mịn motor bên trong firmware. NINA vẫn dùng cùng hệ tọa độ logic.

## 14. Gợi ý cấu hình ban đầu

Với NEMA17 direct-drive:

```text
Maximum position: 128000
Speed: Normal
Motor current (RMS): 400 mA
Microsteps: 1/32
Top-speed delay: 500 - 1000 us
Hold motor when idle: tùy cơ khí
```

Nếu motor chạy quá nhanh:

```text
Tăng Top-speed delay
```

Nếu motor yếu hoặc kêu:

```text
Giảm Speed
Tăng Top-speed delay
Kiểm tra nguồn
```

## 15. Khi cần hỗ trợ

Khi báo lỗi, nên gửi kèm:

- phiên bản driver;
- phiên bản firmware;
- ảnh màn hình Setup;
- microstep đang dùng;
- top-speed delay;
- mức `Motor current (RMS)` và điện áp VM–GND khi motor đang chạy, nếu đo được;
- mô tả cơ khí: nối trực tiếp, pulley hay hộp số.
