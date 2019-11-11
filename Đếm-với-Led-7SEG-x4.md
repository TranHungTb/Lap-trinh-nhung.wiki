# Hướng dẫn sử dụng led 7SEG-x4

- Để hiển thị trên led 7SEG-x4 thì ta sẽ sử dụng phương pháp quét tương tự như quét led [Quét led](https://github.com/TranHungTb/Lap-trinh-nhung/wiki/Led-ma-tr%E1%BA%ADn-8x8). Nếu ta dùng phương pháp như quét led thì khi sử dụng các việc khác nó sẽ ảnh hưởng đến việc hiển thị. Vậy nên ta sẽ dùng timer để cho việc hiển thị led không ảnh hưởng đến các việc khác. 

## Giới thiệu vể leg 7SEG-x4
### Hình mô tả
![led](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/led7seg/7seg-x4.png)
### Sơ đồ chân
![sodo](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/led7seg/Sodochan.png)

- Đây là sơ đồ ví dụ còn có thể led 7SEG-x4 của bạn sẽ khác nên bạn hãy tìm hiểu kĩ module của mình. Hãy tìm datasheet + tên mã, nếu không có hãy dò thử bằng cách dùng nguồn 2v để tìm kiếm và ghi lại các chân a,b,c,d,e,f,g,dp,d1,d2,d3,d4. 
-Phương pháp: 
 Dò sao cho có 1 thanh sáng, giữ 1 thanh còn 1 dây thì quét đi các chân khác nếu nó thay đổi vị trí thanh thì chân giữ là chân dx, còn không chân giữ sẽ là chân a,b, c, d, e, f, g, dp tương ứng với vị trí của đèn.


## Sơ đồ mạch

![mạch](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/led7seg/mach.png)

## Code
### Khởi tạo timer0
// Timer/Counter 0 initialization
// Clock source: System Clock
// Clock value: 125.000 kHz
// Mode: Normal top=0xFF
// OC0 output: Disconnected
// Timer Period: 1 ms
TCCR0=(0<<WGM00) | (0<<COM01) | (0<<COM00) | (0<<WGM01) | (0<<CS02) | (1<<CS01) | (1<<CS00);
TCNT0=0;
OCR0=0x00;

###  Khai báo chân


**#define DK1         PORTC.3**

**#define DK2         PORTC.4**

**#define DK3         PORTC.5**

**#define DK4         PORTC.6**

- Khai báo mã số từ 0-9 trên led 7 thanh dịch từ bin sang hex

**unsigned char number[10] =  {0xC0, 0xF9, 0xA4, 0xB0, 0x99, 0x92, 0x82, 0xF8, 0x80, 0x90};**

### Hàm interrupt

- Nếu bạn dùng CodeVisionAVR thì sau khi khỏi tạo timer theo thông số trên thì sẽ xuất hiện hàm interrupt. Ta sẽ viết luôn việc xuất mã hiển thị led 7SEG trong đây.

interrupt [TIM0_OVF] void timer0_ovf_isr(void)
{

/*
 f = 125000Hz  
 t=1/f = 8  us
 TCNT0: 0 - 255, du?c 256 lan

 T tràn = 256*8 = 2048ms

 dem++   dem tang 3 được tầm 6ms. đây cũng là tần số quét khá phù hợp để việc lưu ảnh trong mắt ta tốt hơn.

 Vì mình sử dụng led Anot chung nên m sẽ để DK1 = 1 còn lại = 0 và thay lần lượt từ 1-4. Nếu led 1 sáng nó sẽ hiển thị số tương ứng với vị trí của nó. Sẽ có thêm một hàm hiển thị để chia tách  dãy số thành từng số lẻ để hiển thị dễ dàng hơn.
*/ 
dem++;

     if(dem == 3)

    {            

        DK4 = 0;

        DK1 = 1;

        PORTB = number[p[0]]; // số ở vị trí 1

    }

    else if(dem == 6)

    {            

        DK1 = 0;

        DK2 = 1;

        PORTB = number[p[1]]; // số ở vị trí 2

    }

    else if(dem == 9)

    {            

        DK2 = 0;

        DK3 = 1;

        PORTB = number[p[2]]; // số ở vị trí 3

    }

    else if(dem == 12)

    {            

        DK3 = 0;

        DK4 = 1;

        PORTB = number[p[3]]; // số ở vị trí 4

        dem = 0;

    }

}

### Hàm hiển thị

 void hienthi(unsigned int temp)

{ 

    unsigned char i;

    // Tach so, luu vao 4 bien P0-p3                 
 
    temp = x;

    for(i = 0; i < 4; i++)

    {    

        p[3 - i] = temp % 10;

        temp = temp / 10;

    }
}


### Vòng lặp


x = 1234; // khai báo tạm giá trị biến x

while (1)

      {    

        hienthi(x);

        delay_ms(1000); // hàm delay không ảnh hưởng đến việc hiển thị

        x++;

      }

}


- Code đầy đủ: [Tại đây](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/led7seg/7seg-x4.c)

## Kết quả led đếm

![led](https://github.com/TranHungTb/Lap-trinh-nhung/blob/master/led7seg/video7seg.gif)

