# 1. Lập trình hiển thị 4x4
- Ở đây chúng ta sẽ tìm hiểu về lập trình nút nhấn 4x4 có thể mở rộng theo ý bạn. Với modul phím 4x4 ta sẽ dùng phương pháp quét để giảm thiểu số chân cần sử dụng. Nó cũng tương tự như phương pháp quét led mà mình đã viết ([Quét led](https://github.com/TranHungTb/Lap-trinh-nhung/wiki/Led-ma-tr%E1%BA%ADn-8x8#k%E1%BA%BFt-qu%E1%BA%A3-hi%E1%BB%83n-th%E1%BB%8B-ch%E1%BB%AF-a)).

## 1.1 Sơ đồ mạch

![nút nhấn](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/matranphim4x4/sodophimb.png)

## 1.2 code
- Khai báo và thư viện chíp và chân I/O

**#include <mega8535.h>**

**#include <delay.h>**

**#define in0 PINA.0**

**#define in1 PINA.1**

**#define in2 PINA.2**

**#define in3 PINA.3**

**#define out0 PORTA.4**

**#define out1 PORTA.5**

**#define out2 PORTA.6**

**#define out3 PORTA.7**

- Đây là mảng mã led cho các vị trí led từ 1-16

**unsigned char maled[16]={0xE1,0xE2,0xE4,0xE8,0xD1,0xD2,0xD4,0xD8,0xB1,0xB2,0xB4,0xB8,0x71,0x72,0x74,0x78};**

- Tiếp theo là hàm quét phím, giá trị trả về sẽ là vị trí của led lấy trong mảng maled ra


**unsigned char quetphim()**

**{**

**unsigned char r,c;**

**PORTA=0x0f;**

 
**if((PINA&0x0f)!=0x0f)    // Kiem tra xem co phim bat ky nao duoc bam hay khong?**

**{**

**delay_us(10);            // Chong nhieu**

**if((PINA&0x0f)!=0x0f)    // Neu dung có phim duoc bam: Bat dau qua trinh quet phim**

**{**

**for(c=1;c<5;c++)      // Quet theo cot**

**{**

**PORTA=~(0x01<<(3+c));   // Lan luot keo cac c?t xuong muc logic 0**

**delay_ms(1);**

**for(r=0;r<4;r++)     // Kiem tra cac hang**

**{**

**if((PINA&(0x01<<(r)))==0)  // Neu hang nao co muc logic 0**

**{**

                                    
**return ((r*4)+c);   // Tra ve ma phim da duoc bam**

**}}}}}**

**return 0;   // Neu khong co phim nao duoc nhan: Tra ve gia tri 0**

**}**

- Bây giờ là code xử lý trong vòng lặp while


**unsigned char Key;**

**Key = quetphim();    // Gan gia tri ky tu tra ve cho bien Key**

**if(Key>0)             // Neu phim duoc bam**

**{**

**PORTB =   maled[Key-1];   // Cho bật led tương ứng với vị trí nút bấm**

**delay_ms(1);**

**}**

**else**

**{**

**PORTB = 0xFF;**     // Tắt led nếu phím không được nhấn

**}**


- Code đầy đủ: [Tại đậy](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/matranphim4x4/matranphim4x4.c)

## 1.3 Kết quả mô phỏng

![phím 4x4](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/matranphim4x4/phim4x4.gif)
***


***
