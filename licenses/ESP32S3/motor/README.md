# Engine motor cho S3

MotionCore.h ban đầu được port từ sketch C3 1.3.25. Hai board hiện dùng chung [MotionPulsePlanner.h](../../Shared/src/MotionPulsePlanner.h); adapter MotionPulseTimer.h vẫn riêng theo board. Xem [LICENSE-MOTION](LICENSE-MOTION) (MIT). Các hash bên dưới là mốc lịch sử, không phải hash của bản hiện tại.

Các thay đổi có chủ đích:

- Core nằm trong namespace motor, chạy duy nhất ở loop. Không đọc/ghi USB hoặc Serial host; reply được trả vào String để dispatcher ngoài gửi qua raw CDC.
- Xóa toàn bộ raw Update.h/OTA/ESP.restart của C3. Chỉ còn interlock g_fwUpdateActive; FirmwareOtaS3 ngoài core là đường ghi OTA duy nhất.
- S3 dùng UART1 TX9/RX7; HBX B12. Giữ EN4/STEP5/DIR6/LED8/HBX A10. Dành USB19/20 cho TinyUSB.
- NVS af2motor riêng; mặc định NEMA17 nhưng chưa arm. MAX rồi POS bắt buộc trước lần Move đầu. Đổi profile dùng lại interlock -1 -> 0 -> 1 -> 3, mặc định NEMA 400 mA và 35YF120 200 mA.
- Không sử dụng vị trí simulator. Mất nguồn khi Move đánh dấu không chắc vị trí, cần SET_POS; lỗi NVS giữ busy marker và không cho arm Move/Hold. USB/diagnostics/OTA vẫn có thể phục hồi.
- CheckedPreferences kiểm tra kết quả ghi; không báo OK cho mutation nếu đã lỗi NVS. Không phát STEP trước khi lưu thành công busy marker.
- Profile NEMA giữ trần 800 mA, profile hộp số thử trần 280 mA RMS (xấp xỉ 396 mA đỉnh), mặc định 200 mA là mốc đã thử. Chưa bảo đảm nhiệt/tải cho mọi cuộn/nguồn.
- Giữ GPTimer ramp, manual/HBX lease, checkpoint, fixed output UI và alias ±1 ở 1/8. Cần kiểm chứng jitter/checkpoint trên S3, không suy từ C3 rằng chắc chắn êm.
- Metadata báo đúng model S3, SIMULATOR=0, dòng/motor/setup thật. Không tự sinh nhiệt độ giả.
- Bản 0.3.1 thêm S3StatusLeds trên GPIO48: đỏ sáng nền và RGB nháy xanh khi Move bằng RMT bất đồng bộ; không đổi pulse ISR/planner/NVS. GPIO8 vẫn là LED ngoài. BAT LED mạch sạc không nối GPIO theo sơ đồ tham khảo, không hứa tắt BAT bằng OTA. Lệnh thử LED chỉ lúc đứng yên, không phát STEP hoặc lưu cấu hình.

MotorHostBridge.h ngoài thư mục này là mailbox một lệnh dưới ModelLock: callback HID chỉ ghi yêu cầu/đọc snapshot. Main thực hiện TMC/NVS ngoài ModelLock rồi công bố Position/moving thật. HALT thay thế yêu cầu chưa chạy; không đổi Reverse giữa lúc đang Move.

Chữ ký SHA-256 của ba file C3 gốc tại thời điểm port (đối chiếu, không phải chữ ký OTA):

| File | SHA-256 |
| --- | --- |
| Esp32_AutoFocus.ino | 53ca897d558217fb2c0b0d0243986b98637fae215c930ea1ec763dd0f863decf |
| MotionPulsePlanner.h | acc07259ad7240eac9ac77d1cf650548bd01a48ec64d4d7b89c86ec1898a1f85 |
| MotionPulseTimer.h | d8f748bdad49f79f4052dd1c9b52daacf0dd25004df9f7f6a42d60489e81efe7 |
