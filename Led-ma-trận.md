# Thiết kế mạch
![mạch](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/led-ma-tran/ledmatran64.jpg)

- Ở đây 8 chân dương của led mình nối vào PORTB, 8 chân âm là PORTD của atmega8.
- Cách thực hiện việc quét led sẽ là xuất ra PORTD lần 1 để xuất mã led hiển thị hàng 1, xuất ra PORTB để bật đèn hàng một sau đó tắt led **PORTD = 0xFF;**, rồi lại quét lần hai. Vì ở đây mình dùng led 8x8 có 8 hàng 8 cột nên cần quét 8 lần để sáng lần lượt từ hàng 1 đến 8 để hiển thị 1 hình ảnh. Vì việc xuất ra PORTB và PORTD là 8 lần 1 hình nên ta đưa nó vào 1 mảng để hiển thị.
- ví dụ mảng cho chữ A:

**unsigned char maled[8]={0x66,0x66,0x66,0x7E,0x7E,0x66,0x66,0x66};** mã led xuất ra cổng PORTB

**unsigned char maquet[8]={0xFE,0xFD,0xFB,0xF7,0xEF,0xDF,0xBF,0x7F};** Xuất ra cổng PORTD bật từ hàng 1 đen 8

- Tiếp theo đó chúng ta viết 1 chương trình lặp chạy từ 0-7 để lấy và xuất dữ liệu trong các mảng


**for(i=0;i<8;i++)**

**{**

**PORTD = 0xFF; //tat toan bo LED**

**PORTB = maled[i];  //xuat ma led dong i**

**PORTD = maquet[i]; //bat sang dong i**

**delay_ms(1);**

**//---------Hien thi xong dong thu 1--------//**

**}**

- Code đầy đủ: [Tại đây!](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/led-ma-tran/matranphim.c)

# Kết quả

- Mô phỏng với bóng led đơn.
Do phần mềm mô phỏng không chạy theo thời gian thực được nên có độ trễ lớn tạo ra hiện tượng này

![led ma trận git](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/led-ma-tran/64ledmatran.gif)

- Mô phỏng với module led matrix 8x8
Còn đây là module led matrix 8x8 đã được tối ưu hóa hơn nên hiển thị được sát với thời gian thực hơn, thật hơn.

![led matrix 8x8](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/led-ma-tran/ledmatrix8x8.gif)


