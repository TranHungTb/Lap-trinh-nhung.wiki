# Khởi tạo timer sử dụng CodeVisionAVR
## Mô hình
![Nhayled](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/Timer-Counter/nhayled.png)

## Khởi tạo timer

![timer](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/Timer-Counter/clock-select-bit-description....png)

- Đầu tiên các bạn khởi tạo chương trình như bình thường sau đó vào tab timer/counter để cài đặt. Ở đây ta sẽ làm việc với timer 0(đây là atmega8535):
- Clock Source: Có 3 chế độ **System Clock**, **T0 pin faling Edge** và **T0 pin Rising Edge**. Nếu bạn sử dụng atmega8 thì sẽ chỉ có 1 chế độ **Systen clock**. **Clock System** là chế độ sử dụng tần số hệ thống thì sẽ cài đặt ở phần **Clock Value**, hai chế độ còn lại là chế độ sử dụng xung ngoài cấp vào chân **T0** của vi điều khiển tương ứng là chế độ đếm theo cạnh xuống và lên và sử dụng trong chế độ Counter nên ta chọn **System Clock** trong chế độ **timer**.
- Clock Value: Có 6 lựa chọn thì lựa chọn đầu tiên là không sử dụng. Các lựa chọn tiếp theo tương ứng là tần số thạnh anh chia 1,8,64,256,1024 và phần mềm đã chia sãn cho ta rồi. Tương ứng với bảng **Table 42** Với các giá trị cài đặt từ 000 đến 101 vào ba bít đầu tiên trên thanh ghi TCCR0. Ở đây mình chọn 125.000 kHz tương ứng trên thanh ghi **TCCR0 = 0b00000011**
- Mode: Có 4 lựa chọn cho chế độ hoạt động được cài đặt bằng hai giá trị **WGM01, WGM00** tương ứng với bit 3, 6 trên thanh ghi **TCCR0** và ta có thể xem cách cài đặt trên **Table 39**. Ở đây ta chọn **Normal** tương ứng trên thanh ghi **TCCR0 = 0b00000011**
- Output: Đầu ra sẽ có 4 sự lựa chọn, tùy theo chế độ mà ta sẽ có có bảng tương ứng với từng chế độ. Ví dụ vừa nãy ta chọn chế độ **Normal**thì tương ứng với **Table 40** với hai giá trị **com01, com00** .Nó cũng được lưu trong thanh ghi **TCCR0** với bit tương ứng là 4,5. Tùy theo ứng dụng thì ta sẽ lựa chọn chế độ cho phù hợp. Ví dụ **Toggle om compare match** là chế độ đảo trạng thái chân đầu ra, chân đầu ra **Timer0** của atmega8535 là **PB3/OC0**...  Trong trường hơp này ta chọn **Disconnected**.
- Overflow Interrupt: Kích hoạt ngắt tràn được ghi vào thanh ghi **TIMSK**. Bit 0 thanh ghi bằng 1 thì ngắt xảy ra được thực thi nếu tràn trong Timer.
- Compare Match Interrupt: Kích hoạt ngắt so sánh cũng được ghi vào thanh ghi **TIMSK** nhưng đổi thành bit 1. Nếu bit 1 bằng 1 thì ngắt so sánh xảy ra còn không thì ngược lại.
- Timer Value: Giá trị bắt đầu của thanh ghi **TCNT0**. Thanh ghi bộ đếm thời gian / bộ đếm cho phép truy cập trực tiếp, cho các hoạt động đọc và ghi đến bộ đếm 8 bit của bộ đếm thời gian / bộ đếm. Ghi vào khối đăng ký TCNT0 (loại bỏ) so sánh trên Timer clock. Sửa đổi bộ đếm (TCNT0) trong khi bộ đếm đang chạy, có nguy cơ bỏ lỡ So sánh so sánh giữa TCNT0 và Thanh ghi OCR0.
- Compare: Giá trị so sánh với **Timer Vale** được lưu trên thanh ghi **OCR0**. **OCR0** là thanh ghi so sánh đầu ra chứa giá trị 8 bit liên tục được so sánh với giá trị bộ đếm (TCNT0). Một kết quả khớp có thể được sử dụng để tạo ngắt so sánh đầu ra hoặc để tạo đầu ra dạng sóng trên chân **OC0**.

- Nếu bạn sử dụng CodeVisionAVR thì bạn sẽ thấy còn 1 tab **Requirements** trong đây 
## Code
- Khi tạo xong bạn sẽ thấy 1 hàm mới xuất hiện

**interrupt [TIM0_OVF] void timer0_ovf_isr(void)**

- Bên trong mình sẽ tính toán để sao cho timer đếm được 1s thì đèn sẽ đổi trạng thái 1 lần. Tần số lựa chọn là 125.000kHz, thời gian để thanh ghi TCNT0 tăng lên 1 đơn vị là: t = 1/f = 1/125000 = 0,008 (ms). TCNT0 đếm từ 0- 255 được 256 xung nhịp nên thời gian T tràn là: T tràn= 256 * 0.008 = 2.048 ms. Để được 1s thì bộ Timer cần tràn số lần là : 1s/2.048ms=488.28125, ta có thể lấy 488 lần nhưng để cho chuẩn xác thì ta có thể thay đổi f, tần số thạnh anh hay số bắt đầu của thanh ghi TCNT0. Ta thấy thay đổi số bắt đầu đếm của thanh ghi TCNT0 là dễ được số tròn và đẹp nhất vì có 256 giá trị để thay đổi. Ta tính toán sao cho thời gian đếm của thanh ghi TCNT0 là một số đẹp. Ví dụ ta cho đếm từ 6 thì TCNT0 sẽ đếm từ 6-255 được 250 xung nhịp nên thời gian T tràn là: 250*8=2 ms khá tròn phải không. Vậy để được 1 giây thì bộ Timer cần tràn 500 lần, ta sẽ sử dụng 1 biến đếm để đếm việc tràn.

**{**
**dem++;**

**TCNT0 = 6;**  //Thanh ghi lại bắt đầu lại từ 6 sau mỗi lần tràn
**}**

- Còn trong vòng lặp 

**if(dem >=500){**   

**PORTB = ~PORTB;** // đảo trạng thái PORTB

**dem=0;**         // Set lại đếm =0

**}**
- Code đầy đủ: [Tại đây!](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/Timer-Counter/timer0.c)
## Kết quả nháy

![Nhayled](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/Timer-Counter/nhayled.gif)
