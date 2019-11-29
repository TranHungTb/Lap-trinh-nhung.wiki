*Welcome to the Lap-trinh-nhung wiki!*

* Trong đây là tài liệu học AVR đầy đủ và chi tiết. Tài liệu sẽ bao gồm các bài học, mẫu hay những dự án nhỏ để hiểu biết thêm về vi điêu khiển.

# Mục lục

# 1. Led ma trận 8x8
## 1.1 Thiết kế mạch

![mạch](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/led-ma-tran/ledmatran64.jpg?raw=true)

** Code
### Hiển thị chữ
- Ở đây 8 chân dương của led mình nối vào PORTB, 8 chân âm là PORTD của atmega8.
- Cách thực hiện việc quét led sẽ là xuất ra PORTD lần 1 để xuất mã led hiển thị hàng 1, xuất ra PORTB để bật đèn hàng một sau đó tắt led **PORTD = 0xFF;**, rồi lại quét lần hai. Vì ở đây mình dùng led 8x8 có 8 hàng 8 cột nên cần quét 8 lần để sáng lần lượt từ hàng 1 đến 8 để hiển thị 1 hình ảnh. Vì việc xuất ra PORTB và PORTD là 8 lần 1 hình nên ta đưa nó vào 1 mảng để hiển thị.
- ví dụ mảng cho chữ A:

**unsigned char maled[8]={0x66,0x66,0x66,0x7E,0x7E,0x66,0x66,0x66};** mã led xuất ra cổng PORTB

**unsigned char maquet[8]={0xFE,0xFD,0xFB,0xF7,0xEF,0xDF,0xBF,0x7F};** Xuất ra cổng PORTD bật từ hàng 1 đen 8

- > Tiếp theo đó chúng ta viết 1 chương trình lặp chạy từ 0-7 để lấy và xuất dữ liệu trong các mảng


**for(i=0;i<8;i++)**

**{**

**PORTD = 0xFF; //tat toan bo LED**

**PORTB = maled[i];  //xuat ma led dong i**

**PORTD = maquet[i]; //bat sang dong i**

**delay_ms(1);**


**}**

- Code đầy đủ: [Tại đây!](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/led-ma-tran/matranphim.c)

### Kết quả hiển thị chữ A

- Mô phỏng với bóng led đơn.
Do phần mềm mô phỏng không chạy theo thời gian thực được nên có độ trễ lớn tạo ra hiện tượng này

![led ma trận git](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/led-ma-tran/64ledmatran.gif)

- Mô phỏng với module led matrix 8x8
Còn đây là module led matrix 8x8 đã được tối ưu hóa hơn nên hiển thị được sát với thời gian thực hơn, thật hơn.

![led matrix 8x8](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/led-ma-tran/ledmatrix8x8.gif)

### Đếm từ 0-9
- Để việc đếm từ 0-9 cho thuận loại thì ta đưa mã led vào một mảng hai chiều

**unsigned char maled10[10][8]=**

**{**

**{0x1C,0x22,0x32,0x2A,0x26,0x22,0x1C,0x00}, //0**

**{0x08,0x0C,0x08,0x08,0x08,0x08,0x1C,0x00}, //1**

**{0x1C,0x22,0x20,0x18,0x04,0x02,0x3E,0x00}, //2**

**{0x1C,0x22,0x20,0x1C,0x20,0x22,0x1C,0x00}, //3**

**{0x10,0x18,0x14,0x12,0x3E,0x10,0x10,0x00}, //4**

**{0x3E,0x02,0x02,0x1E,0x20,0x22,0x1C,0x00}, //5**

**{0x18,0x04,0x02,0x1E,0x22,0x22,0x1C,0x00}, //6**

**{0x3E,0x20,0x10,0x08,0x04,0x04,0x04,0x00}, //7**

**{0x1C,0x22,0x22,0x1C,0x22,0x22,0x1C,0x00}, //8**

**{0x1C,0x22,0x22,0x3C,0x20,0x10,0x0C,0x00} //9**

**};**

**unsigned char maquet[8]={0xFE,0xFD,0xFB,0xF7,0xEF,0xDF,0xBF,0x7F};**  //mã bật từ hàng 1-8

- Tiếp theo đó ta cũng viết một vòng lặp có 3 biến i, j ,q. Biến i để thực hiện việc thay đổi mã từ hàng 1 đến 8. Biến j để thay đổi mảng cần lấy tương ứng với các số từ 0-9. Để việc đếm số diễn ra từ từ thì ta cần delay để delay thời gian hiển thị thì ta cần dùng biến q vì ở đây ta không thể dùng hàm delay. Nếu dùng hàm delay thì dèn sẽ tắt chứ không hiển thị, vì vậy ta sẽ cho vòng lặp hiển thị một số lặp lại một số lần tương đối tùy theo ý để điều chỉnh thời gian hiển thị.

**for(j=0; j<10; j++)**

**{**

**for(q=0; q<10; q++) //Thay đổi q để đếm nhanh chậm, nếu thực tế nên cho <500 trở lên**

**{**

**for(i=0;i<8; i++)**

**{**

**PORTD = 0xFF; //tat toan bo LED**

**PORTB = maled10[j][i];  //xuat ma led dong i**

**PORTD = maquet[i];**

**delay_ms(1);**

**}}}**

### Kết quả đếm từ 0-9

-Đây là mô phỏng nên có nhấp nháy vì nó chạy chậm so với thực tế còn thực tế thì sẽ ok hơn

![0-9](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/led-ma-tran/0-9.gif)

***