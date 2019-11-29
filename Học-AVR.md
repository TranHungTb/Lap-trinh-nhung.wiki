*Welcome to the Lap-trinh-nhung wiki!*

* Trong đây là tài liệu học AVR đầy đủ và chi tiết. Tài liệu sẽ bao gồm các bài học, mẫu hay những dự án nhỏ để hiểu biết thêm về vi điêu khiển.

# Mục lục

[1. Led ma trận 8x8](https://github.com/TranHungTb/Lap-trinh-nhung/wiki/H%E1%BB%8Dc-AVR/_edit#1-led-ma-tr%E1%BA%ADn-8x8)

[2. Ma trận nút nhấn](https://github.com/TranHungTb/Lap-trinh-nhung/wiki/H%E1%BB%8Dc-AVR/_edit#2-ma-tr%E1%BA%ADn-n%C3%BAt-nh%E1%BA%A5n)

[3. Bài viết hướng dẫn làm móc khóa led trái tim với attiny 13](https://github.com/TranHungTb/Lap-trinh-nhung/wiki/H%E1%BB%8Dc-AVR/_edit#3-b%C3%A0i-vi%E1%BA%BFt-h%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-l%C3%A0m-m%C3%B3c-kh%C3%B3a-led-tr%C3%A1i-tim-v%E1%BB%9Bi-attiny-13)

[4 Khởi tạo timer sử dụng CodeVisionAVR](https://github.com/TranHungTb/Lap-trinh-nhung/wiki/H%E1%BB%8Dc-AVR/_edit#4-kh%E1%BB%9Fi-t%E1%BA%A1o-timer-s%E1%BB%AD-d%E1%BB%A5ng-codevisionavr)

[5. Hướng dẫn sử dụng led 7SEG-x4](https://github.com/TranHungTb/Lap-trinh-nhung/wiki/H%E1%BB%8Dc-AVR/_edit#5-h%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-s%E1%BB%AD-d%E1%BB%A5ng-led-7seg-x4)

***

# 1. Led ma trận 8x8
## 1.1 Thiết kế mạch

![mạch](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/led-ma-tran/ledmatran64.jpg?raw=true)

## 1.2 Code
### 1.2.1 Hiển thị chữ
- Ở đây 8 chân dương của led mình nối vào PORTB, 8 chân âm là PORTD của atmega8.
- Cách thực hiện việc quét led sẽ là xuất ra PORTD lần 1 để xuất mã led hiển thị hàng 1, xuất ra PORTB để bật đèn hàng một sau đó tắt led **PORTD = 0xFF;**, rồi lại quét lần hai. Vì ở đây mình dùng led 8x8 có 8 hàng 8 cột nên cần quét 8 lần để sáng lần lượt từ hàng 1 đến 8 để hiển thị 1 hình ảnh. Vì việc xuất ra PORTB và PORTD là 8 lần 1 hình nên ta đưa nó vào 1 mảng để hiển thị.
- ví dụ mảng cho chữ A:

>_unsigned char maled[8]={0x66,0x66,0x66,0x7E,0x7E,0x66,0x66,0x66};_mã led xuất ra PORTB

>_unsigned char maquet[8]={0xFE,0xFD,0xFB,0xF7,0xEF,0xDF,0xBF,0x7F};_ Xuất ra cổng PORTD bật từ hàng 1 đen 8

-  Tiếp theo đó chúng ta viết 1 chương trình lặp chạy từ 0-7 để lấy và xuất dữ liệu trong các mảng


> _for(i=0;i<8;i++)_

> _{_

> _PORTD = 0xFF; //tat toan bo LED_

> _PORTB = maled[i];  //xuat ma led dong i_

> _PORTD = maquet[i]; //bat sang dong i_

> _delay_ms(1);_


> _}_

- Code đầy đủ: [Tại đây!](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/led-ma-tran/ledmatran.c)

### 1.2.2 Kết quả hiển thị chữ A

- Mô phỏng với bóng led đơn.
Do phần mềm mô phỏng không chạy theo thời gian thực được nên có độ trễ lớn tạo ra hiện tượng này

![led ma trận git](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/led-ma-tran/64ledmatran.gif?raw=true)

- Mô phỏng với module led matrix 8x8
Còn đây là module led matrix 8x8 đã được tối ưu hóa hơn nên hiển thị được sát với thời gian thực hơn, thật hơn.

![led matrix 8x8](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/led-ma-tran/ledmatrix8x8.gif)

### 1.2.3 Đếm từ 0-9
- Để việc đếm từ 0-9 cho thuận loại thì ta đưa mã led vào một mảng hai chiều

> _unsigned char maled10[10][8]=_

> _{_

> _{0x1C,0x22,0x32,0x2A,0x26,0x22,0x1C,0x00}, //0_

> _{0x08,0x0C,0x08,0x08,0x08,0x08,0x1C,0x00}, //1_

> _{0x1C,0x22,0x20,0x18,0x04,0x02,0x3E,0x00}, //2_

> _{0x1C,0x22,0x20,0x1C,0x20,0x22,0x1C,0x00}, //3_

> _{0x10,0x18,0x14,0x12,0x3E,0x10,0x10,0x00}, //4_

> _{0x3E,0x02,0x02,0x1E,0x20,0x22,0x1C,0x00}, //5_

> _{0x18,0x04,0x02,0x1E,0x22,0x22,0x1C,0x00}, //6_

> _{0x3E,0x20,0x10,0x08,0x04,0x04,0x04,0x00}, //7_

> _{0x1C,0x22,0x22,0x1C,0x22,0x22,0x1C,0x00}, //8_

> _{0x1C,0x22,0x22,0x3C,0x20,0x10,0x0C,0x00} //9_

> _};_

> _unsigned char maquet[8]={0xFE,0xFD,0xFB,0xF7,0xEF,0xDF,0xBF,0x7F};_  //mã bật từ hàng 1-8

- Tiếp theo đó ta cũng viết một vòng lặp có 3 biến i, j ,q. Biến i để thực hiện việc thay đổi mã từ hàng 1 đến 8. Biến j để thay đổi mảng cần lấy tương ứng với các số từ 0-9. Để việc đếm số diễn ra từ từ thì ta cần delay để delay thời gian hiển thị thì ta cần dùng biến q vì ở đây ta không thể dùng hàm delay. Nếu dùng hàm delay thì dèn sẽ tắt chứ không hiển thị, vì vậy ta sẽ cho vòng lặp hiển thị một số lặp lại một số lần tương đối tùy theo ý để điều chỉnh thời gian hiển thị.

> _for(j=0; j<10; j++)_

> _{_

> _for(q=0; q<10; q++) //Thay đổi q để đếm nhanh chậm, nếu thực tế nên cho <500 trở lên_

> _{_

> _for(i=0;i<8; i++)_

> _{_

> _PORTD = 0xFF; //tat toan bo LED_

> _PORTB = maled10[j][i];  //xuat ma led dong i_

> _PORTD = maquet[i];_

> _delay_ms(1);_

> _}}}_

### 1.2.4 Kết quả đếm từ 0-9

-Đây là mô phỏng nên có nhấp nháy vì nó chạy chậm so với thực tế còn thực tế thì sẽ ok hơn

![0-9](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/led-ma-tran/0-9.gif)

***

***
# 2. Ma trận nút nhấn
- Ở đây chúng ta sẽ tìm hiểu về lập trình nút nhấn 4x4 có thể mở rộng theo ý bạn. Với modul phím 4x4 ta sẽ dùng phương pháp quét để giảm thiểu số chân cần sử dụng. Nó cũng tương tự như phương pháp quét led mà mình đã viết ([Led ma trận 8x8](https://github.com/TranHungTb/Lap-trinh-nhung/wiki/H%E1%BB%8Dc-AVR/_edit#1-led-ma-tr%E1%BA%ADn-8x8)) ở bên trên.

## 2.1 Sơ đồ mạch

![nút nhấn](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/matranphim4x4/sodophimb.png)

## 2.2 code
- Khai báo và thư viện chíp và chân I/O

> _#include <mega8535.h>_

> _#include <delay.h>_

> _#define in0 PINA.0_

> _#define in1 PINA.1_

> _#define in2 PINA.2_

> _#define in3 PINA.3_

> _#define out0 PORTA.4_

> _#define out1 PORTA.5_

> _#define out2 PORTA.6_

> _#define out3 PORTA.7_

- Đây là mảng mã led cho các vị trí led từ 1-16

> _unsigned char maled[16]={0xE1,0xE2,0xE4,0xE8,0xD1,0xD2,0xD4,0xD8,0xB1,0xB2,0xB4,0xB8,0x71,0x72,0x74,0x78};_

- Tiếp theo là hàm quét phím, giá trị trả về sẽ là vị trí của led lấy trong mảng maled ra


> _unsigned char quetphim()_

> _{_

> _unsigned char r,c;_

> _PORTA=0x0f;_
>  
> _if((PINA&0x0f)!=0x0f)    // Kiem tra xem co phim bat ky nao duoc bam hay khong?_

> _{_

> _delay_us(10);            // Chong nhieu_

> _if((PINA&0x0f)!=0x0f)    // Neu dung có phim duoc bam: Bat dau qua trinh quet phim_

> _{_

> _for(c=1;c<5;c++)      // Quet theo cot_

> _{_

> _PORTA=~(0x01<<(3+c));   // Lan luot keo cac c?t xuong muc logic 0_

> _delay_ms(1);_

> _for(r=0;r<4;r++)     // Kiem tra cac hang_

> _{_

> _if((PINA&(0x01<<(r)))==0)  // Neu hang nao co muc logic 0_

> _{_

>                                     
> _return ((r*4)+c);   // Tra ve ma phim da duoc bam_

> _}}}}}_

> _return 0;   // Neu khong co phim nao duoc nhan: Tra ve gia tri 0_

> _}_

- Bây giờ là code xử lý trong vòng lặp while


> _unsigned char Key;_

> _Key = quetphim();    // Gan gia tri ky tu tra ve cho bien Key_

> _if(Key>0)             // Neu phim duoc bam_

> _{_

> _PORTB =   maled[Key-1];   // Cho bật led tương ứng với vị trí nút bấm_

> _delay_ms(1);_

> _}_

> _else_

> _{_

> _PORTB = 0xFF;     // Tắt led nếu phím không được nhấn_

> _}_


- Code đầy đủ: [Tại đậy](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/matranphim4x4/matranphim4x4.c)

## 2.3 Kết quả mô phỏng

![phím 4x4](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/matranphim4x4/phim4x4.gif)
***

***

# 3. Bài viết hướng dẫn làm móc khóa led trái tim với attiny 13
- Bạn có thể làm móc khóa, hay 1 bảng led trái tim to hơn hoặc thay thế led nháy theo ý bạn muốn
## 3.1 Thiết bị sử dụng
- 1 Chip Attyny 13
- 1 74595
- 16 led smd 1206, 0805 hoặc 0605
- 1 Đế pin 2032
- 1 Pin 2032
- 1 trở smd 10k
- 16 trở smd 220R
- Keo  epoxy resin(để phủ mạch cho đẹp)
- Ảnh mong muốn gắn lên móc khóa
- Các công cụ hỗ trợ làm mạch khác như mỏ hàn, thiếc, phíp đồng......


## 3.2 Mạch mô phỏng

![Sơ đồ mô phỏng](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/ledtraitimatty13/machledtraitimbe.png)
## 3.3 Code

> _/*****************************************************_

> _Chip type               : ATtiny13A_
> _AVR Core Clock frequency: 9.600000 MHz_
> _Memory model            : Tiny_
> _External RAM size       : 0_
> _Data Stack size         : 16_
> _*****************************************************/_
> _#include <stdlib.h>_
> _#include <tiny13a.h>_
> _#include <delay.h>_


> _void sang(char loai);_
> _void nhapNhayTatCa();_
> _void chayMotCaiMotXepHinh(char direction);_
> _void huychDen(char direction, char coChayLen);_
> _void addOne();_


> _void addOne() {_
>      _PORTB = 7;_
>      _PORTB = 1;_
> _}_

> _void addZero();_
> _void addZero() {_
>      _PORTB = 6;_
>      _PORTB = 0;_
> _}_

> _void addOneMulti(char time) {_
>     _time++;_
>     _while (time --) {_
>         _addOne();_
>     _}_
> _}_

> _void addZeroMulti(char time) {_
>     _time++;_
>     _while (time --) {_
>            _addZero();_
>     _}_
> _}_




> _void main(void)_
> _{_
>     _char i = 0;_
> _#pragma optsize-_
> _CLKPR=0x80;CLKPR=0x00;_
> _#ifdef _OPTIMIZE_SIZE__
> _#pragma optsize+_
> _#endif_
> _PORTB=0x30;DDRB=0x07;TCCR0A=0x00;TCCR0B=0x00;TCNT0=0x00;OCR0A=0x00;OCR0B=0x00;GIMSK=0x00;MCUCR=0x00;_
> _TIMSK0=0x00;ACSR=0x80;ADCSRB=0x00;DIDR0=0x00;ADCSRA=0x00;_
>  

> _while (1)_
> _{_
>       _if(PINB.4==0) {_
>         _++i;_
>         _if(i==1){         _
>              _chayMotCaiMotXepHinh(1);_
>         _} else if(i==2) {_
>             _huychDen(-1, -1);_
>         _} else if (i==4) {_
>             _huychDen(1, -1);_
>         _} else if (i==6) {_
>             _huychDen(-1, 1);      _
>         _} else if (i==11) {_
>             _huychDen(1,1);  _
>         _} else if (i==10) {_
>             _chayMotCaiMotXepHinh(-1);_
>         _} else if (i==5) {_
>             _chayMotCaiMotXepHinh(1);  _
>         _} else if (i==7) {_
>             _chayVaoGiuaXepHinh();_
>         _} else if (i==9) {_
>             _sang(1);  _
>         _} else if (i==3) {_
>             _sang(2);    _
>         _} else if (i==8) {_
>             _sang(3);   _
>         _} else if (i==12) {_
>             _i = 0;_
>         _} _
>          _sang(3); _
>       _}_
> _}_
> _}_



> _// so 1: sáng sen ke. 2 sáng d?n .. 3 t?t dàn_
> _void sang(char loai) {_
>     _char i = 0;_
>     
>     _while(i<9){  _
>         _if (loai == 1) {_
>             _addOne();_
>             _delay_ms(250);   _
>             _addZero();_
>             _delay_ms(250);_
>         _} else if (loai == 2) {_
>             _addOne();_
>             _delay_ms(250);  _
>         _} else {_
>             _addZero();_
>             _delay_ms(250);_
>         _}        _
>         _i++;_
>     _}_
> _}_


> _// so 2_
> _void chayMotCaiMotXepHinh(char direction) {_
>     _char i = 0;_
>     _for (;i<8;++i) {  _
>         _char i2 = 0;_
>         _for (i2 = 0;i2<8-i;++i2) {_
>             _if (i2>0) {_
>                 _if (direction == 1) {_
>                     _den[i2-1] = 0;_
>                 _} else {_
>                     _den[7 - (i2-1)] = 0;                    _
>                 _}_
>                 
>             _}_
>             _if (direction == 1) {_
>                 _den[i2] = 1;_
>             _} else {_
>                 _den[7 - i2] = 1;_
>             _}_
>             
>             _hienThiDen();_
>             _delay_ms(250);_
>         _}_
>         _delay_ms(250);_
>     _}    _
> _}_

> _// so 3_

> _void huychDen(char direction, char coChayLen) {_
>     _char i = 7;    _
>     _for (;i>0;i--) {  _
>         _char i2 = 0;_
>         _for (i2 = 0;i2<10-i;i2++) {_
>             _if (i2>0) {_
>                  _if (direction == 1) {_
>                     _den[i2-1] = 0;_
>                 _} else {_
>                     _den[7 - (i2-1)] = 0;                    _
>                 _}_
>             _}_
>             _if (direction == 1) {_
>                 _den[i2] = 1;_
>             _} else {_
>                 _den[7 - i2] = 1;_
>             _}_
>             _hienThiDen();_
>             _delay_ms(250);_
>         _}                _
>         _if (coChayLen == 1) {_
>             _chayThatNhanhTuCuHuynh(7 - i, direction);_
>         _}_
>         _//delay_ms(250);_
>     _} _
> _}_

> _// so 4_
> _//  Hien thi 8 den tu mang truyen vao  ..can delay_
> _char den[8] = {0,0,0,0, 0,0,0,0};_
> _void hienThiDen() {_
>     _char i = 0;_
>     _for (i=0; i<9; i++) {_
>         _if (den[i] == 1) {_
>             _addOne();_
>         _} else {_
>             _addZero();_
>         _}_
>     _}_
> _}_

> _//so 5_
> _void chayVaoGiuaXepHinh() {_
>     _char i = 0;_
>     _for (;i<8;i++) {  _
>         _char i2 = 0;_
>         _for (i2 = 0;i2<4-i;i2++) {_
>             _if (i2>0) {_
>                 _den[i2-1] = 0;_
>                 _den[7-i2+1]= 0;_
>             _}_
>             _den[7-i2] = 1;_
>             _den[i2] = 1;_
>             _hienThiDen();_
>             _delay_ms(250);_
>         _}_
>         _delay_ms(250);_
>     _} _
> _}_

> _//so 6_
> _void chayThatNhanhTuCuHuynh(char viTriHuych, char direction) {_
>     _char i = viTriHuych;_
>     _for (; i<8; i ++) {_
>         _if (i>0) {_
>             _if (direction == 1) {_
>                 _den[i-1] = 0;_
>             _} else {_
>                 _den[7 - (i-1)] = 0;                    _
>             _}_
>                 
>         _}_
>         _if (direction == 1) {_
>             _den[i] = 1;_
>         _} else {_
>             _den[7 - i] = 1;_
>         _} _
>         _hienThiDen();_
>         _delay_ms(250);_
>     _}              _
>     
>     _for (i = 7; i >= viTriHuych + 1; i --) {_
>         _if (i<7) {_
>             _if (direction == 1) {_
>                 _den[i+1] = 0;_
>             _} else {_
>                 _den[7 - (i+1)] = 0;                    _
>             _}_
>                 
>         _}_
>         _if (direction == 1) {_
>             _den[i] = 1;_
>         _} else {_
>             _den[7 - i] = 1;_
>         _} _
>         _hienThiDen();_
>         _delay_ms(400);_
>     _}_
> _}_
> _// so 7 không dùng do không du bo nho_
> _void chayVaoGiua(char time) {_
>     _while (--time) {_
>        _char i = 0;_
>        _for (;i<4;i++) {_
>             _if (i>0) {_
>                 _den[i-1] = 0;_
>                 _den[7-i+1]= 0;_
>             _}_
>             _den[7-i] = 1;_
>             _den[i] = 1;_
>             _hienThiDen();_
>             _delay_ms(250);_
>             _if (i == 3) {_
>                 _den[3] = 0;_
>                 _den[4] = 0;_
>                 _hienThiDen();_
>                 _delay_ms(250);_
>             _}_
>         _}_
>     _}_
> _}_


> _// so 8 : ko dùng do không du bo nho_
> _void nhapNhayTatCa() {_
>     _char i = 0;_
>     _while(i<8){_
>         _addOneMulti(8);_
>         _delay_ms(250);_
>         _addZeroMulti(8);_
>         _delay_ms(250);    _
>         _++i;_
>     _}_
> _}_



- Tuy code có viết 8 hiệu ứng nhưng do vấn đề về bộ nhớ nên chỉ sử dụng có 6 hiệu ứng, bạn nào muốn hiệu ứng nào có thể thay đổi theo ý thích.
- File code: [Tải code](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/ledtraitimatty13/traitim.c)
- File hex  : [Tải hex](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/ledtraitimatty13/traitim.hex)

## 3.4 Mạch in

![mạch in](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/ledtraitimatty13/machin.png)

-Tải file mạch in: [Tại đây!](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/ledtraitimatty13/traitimbe.pdf)

## 3.5 Sản phẩm
- Sau khi hoàn thành mạch và đã chạy thì ta đổ 1 lớp keo epoxy resin lên cho mạch bằng phẳng vs mấy con chip bị nhô lên ý.
- Tiếp theo ta in ảnh màu và dán lên đó rồi đổ thêm một lớp keo epoxy resin nữa để cho ảnh bóng đẹp và chống nước.
- Cuối cùng là thành quả:


![ảnh](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/ledtraitimatty13/mockhoatraitim.jpg)

![Video](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/ledtraitimatty13/mockhoatraitim.gif)

***
***
# 4 Khởi tạo timer sử dụng CodeVisionAVR
## 4.1 Mô hình
![Nhayled](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/Timer-Counter/nhayled.png)

## 4.2 Khởi tạo timer

![timer](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/Timer-Counter/clock-select-bit-description....png)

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
## 4.3 Code
- Khi tạo xong bạn sẽ thấy 1 hàm mới xuất hiện

> _interrupt [TIM0_OVF] void timer0_ovf_isr(void)_

- Bên trong mình sẽ tính toán để sao cho timer đếm được 1s thì đèn sẽ đổi trạng thái 1 lần. Tần số lựa chọn là 125.000kHz, thời gian để thanh ghi TCNT0 tăng lên 1 đơn vị là: t = 1/f = 1/125000 = 0,008 (ms). TCNT0 đếm từ 0- 255 được 256 xung nhịp nên thời gian T tràn là: T tràn= 256 * 0.008 = 2.048 ms. Để được 1s thì bộ Timer cần tràn số lần là : 1s/2.048ms=488.28125, ta có thể lấy 488 lần nhưng để cho chuẩn xác thì ta có thể thay đổi f, tần số thạnh anh hay số bắt đầu của thanh ghi TCNT0. Ta thấy thay đổi số bắt đầu đếm của thanh ghi TCNT0 là dễ được số tròn và đẹp nhất vì có 256 giá trị để thay đổi. Ta tính toán sao cho thời gian đếm của thanh ghi TCNT0 là một số đẹp. Ví dụ ta cho đếm từ 6 thì TCNT0 sẽ đếm từ 6-255 được 250 xung nhịp nên thời gian T tràn là: 250*8=2 ms khá tròn phải không. Vậy để được 1 giây thì bộ Timer cần tràn 500 lần, ta sẽ sử dụng 1 biến đếm để đếm việc tràn.

> _{_
> _dem++;_

> _TCNT0 = 6;  //Thanh ghi lại bắt đầu lại từ 6 sau mỗi lần tràn_
> _}_

- Còn trong vòng lặp 

> _if(dem >=500){*  _

> _PORTB = ~PORTB; // đảo trạng thái PORTB_

> _dem=0;         // Set lại đếm =0_

> _}_

- Code đầy đủ: [Tại đây!](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/Timer-Counter/timer0.c)
## 4.4 Kết quả nháy

![Nhayled](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/Timer-Counter/nhayled.gif)

***

***

# 5. Hướng dẫn sử dụng led 7SEG-x4

- Để hiển thị trên led 7SEG-x4 thì ta sẽ sử dụng phương pháp quét tương tự như quét led [Quét led](https://github.com/TranHungTb/Lap-trinh-nhung/wiki/Led-ma-tr%E1%BA%ADn-8x8). Nếu ta dùng phương pháp như quét led thì khi sử dụng các việc khác nó sẽ ảnh hưởng đến việc hiển thị. Vậy nên ta sẽ dùng timer để cho việc hiển thị led không ảnh hưởng đến các việc khác. 

## 5.1 Giới thiệu vể leg 7SEG-x4
### 5.1.1 Hình mô tả
![led](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/led7seg/7seg-x4.png)
### 5.1.2 Sơ đồ chân
![sodo](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/led7seg/Sodochan.png)

- Đây là sơ đồ ví dụ còn có thể led 7SEG-x4 của bạn sẽ khác nên bạn hãy tìm hiểu kĩ module của mình. Hãy tìm datasheet + tên mã, nếu không có hãy dò thử bằng cách dùng nguồn 2v để tìm kiếm và ghi lại các chân a,b,c,d,e,f,g,dp,d1,d2,d3,d4. 
-Phương pháp: 
 Dò sao cho có 1 thanh sáng, giữ 1 thanh còn 1 dây thì quét đi các chân khác nếu nó thay đổi vị trí thanh thì chân giữ là chân dx, còn không chân giữ sẽ là chân a,b, c, d, e, f, g, dp tương ứng với vị trí của đèn.


## 5.2 Sơ đồ mạch

![mạch](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/led7seg/mach.png)

## 5.3 Code
### 5.3.1 Khởi tạo timer0
// Timer/Counter 0 initialization
// Clock source: System Clock
// Clock value: 125.000 kHz
// Mode: Normal top=0xFF
// OC0 output: Disconnected
// Timer Period: 1 ms
TCCR0=(0<<WGM00) | (0<<COM01) | (0<<COM00) | (0<<WGM01) | (0<<CS02) | (1<<CS01) | (1<<CS00);
TCNT0=0;
OCR0=0x00;

### 5.3.2  Khai báo chân


**#define DK1         PORTC.3**

**#define DK2         PORTC.4**

**#define DK3         PORTC.5**

**#define DK4         PORTC.6**

- Khai báo mã số từ 0-9 trên led 7 thanh dịch từ bin sang hex

**unsigned char number[10] =  {0xC0, 0xF9, 0xA4, 0xB0, 0x99, 0x92, 0x82, 0xF8, 0x80, 0x90};**

### 5.3.3 Hàm interrupt

- Nếu bạn dùng CodeVisionAVR thì sau khi khỏi tạo timer theo thông số trên thì sẽ xuất hiện hàm interrupt. Ta sẽ viết luôn việc xuất mã hiển thị led 7SEG trong đây.

> _interrupt [TIM0_OVF] void timer0_ovf_isr(void)_
> _{_

/*
 f = 125000Hz  
 t=1/f = 8  us
 TCNT0: 0 - 255, du?c 256 lan

 T tràn = 256*8 = 2048ms

 dem++   dem tang 3 được tầm 6ms. đây cũng là tần số quét khá phù hợp để việc lưu ảnh trong mắt ta tốt hơn.

 Vì mình sử dụng led Anot chung nên m sẽ để DK1 = 1 còn lại = 0 và thay lần lượt từ 1-4. Nếu led 1 sáng nó sẽ hiển thị số tương ứng với vị trí của nó. Sẽ có thêm một hàm hiển thị để chia tách  dãy số thành từng số lẻ để hiển thị dễ dàng hơn.
*/ 
> _dem++;_

>      _if(dem == 3)_

>     _{            _

>         _DK4 = 0;_

>         _DK1 = 1;_

>         _PORTB = number[p[0]]; // số ở vị trí 1_

>     _}_

>     _else if(dem == 6)_

>     _{            _

>         _DK1 = 0;_

>         _DK2 = 1;_

>         _PORTB = number[p[1]]; // số ở vị trí 2_

>     _}_

>     _else if(dem == 9)_

>     _{            _

>         _DK2 = 0;_

>         _DK3 = 1;_

>         _PORTB = number[p[2]]; // số ở vị trí 3_

>     _}_

>     _else if(dem == 12)_

>     _{            _

>         _DK3 = 0;_

>         _DK4 = 1;_

>         _PORTB = number[p[3]]; // số ở vị trí 4_

>         _dem = 0;_

>     _}_

> _}_

### 5.3.4 Hàm hiển thị

 > _void hienthi(unsigned int temp)_

> _{ _

>     _unsigned char i;_

>     _// Tach so, luu vao 4 bien P0-p3                 _
>  
>     _temp = x;_

>     _for(i = 0; i < 4; i++)_

>     _{    _

>         _p[3 - i] = temp % 10;_

>         _temp = temp / 10;_

>     _}_
> _}_


### 5.3.5 Vòng lặp


> _x = 1234; // khai báo tạm giá trị biến x_

> _while (1)_

>       _{    _

>         _hienthi(x);_

>         _delay_ms(1000); // hàm delay không ảnh hưởng đến việc hiển thị_

>         _x++;_

>       _}_

> _}_


- Code đầy đủ: [Tại đây](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/led7seg/7seg-x4.c)

## 5.4 Kết quả led đếm

![led](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/AVR/led7seg/video7seg.gif)

