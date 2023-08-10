```
#include <avr/io.h>
#include <util/delay.h>

#define LCD_DATA_DDR DDRB
#define LCD_DATA_PORT PORTB
#define LCD_CTRL_DDR DDRD
#define LCD_CTRL_PORT PORTD
#define RS PD0
#define RW PD1
#define E PD2

void lcd_send_command(uint8_t command) {
    LCD_CTRL_PORT &= ~(1 << RS);  // RS = 0 for command
    LCD_CTRL_PORT &= ~(1 << RW);  // RW = 0 for write
    LCD_CTRL_PORT |= (1 << E);    // Enable high
    LCD_DATA_PORT = (LCD_DATA_PORT & 0xF0) | (command >> 4);  // Send higher 4 bits
    LCD_CTRL_PORT &= ~(1 << E);   // Enable low
    _delay_us(1);                 // Delay

    LCD_CTRL_PORT |= (1 << E);    // Enable high
    LCD_DATA_PORT = (LCD_DATA_PORT & 0xF0) | (command & 0x0F);  // Send lower 4 bits
    LCD_CTRL_PORT &= ~(1 << E);   // Enable low
    _delay_us(1);                 // Delay
}

void lcd_send_data(uint8_t data) {
    LCD_CTRL_PORT |= (1 << RS);   // RS = 1 for data
    LCD_CTRL_PORT &= ~(1 << RW);  // RW = 0 for write
    LCD_CTRL_PORT |= (1 << E);    // Enable high
    LCD_DATA_PORT = (LCD_DATA_PORT & 0xF0) | (data >> 4);  // Send higher 4 bits
    LCD_CTRL_PORT &= ~(1 << E);   // Enable low
    _delay_us(1);                 // Delay

    LCD_CTRL_PORT |= (1 << E);    // Enable high
    LCD_DATA_PORT = (LCD_DATA_PORT & 0xF0) | (data & 0x0F);  // Send lower 4 bits
    LCD_CTRL_PORT &= ~(1 << E);   // Enable low
    _delay_us(1);                 // Delay
}

void lcd_init() {
    // Initialize data and control pins
    LCD_DATA_DDR |= 0x0F;
    LCD_CTRL_DDR |= (1 << RS) | (1 << RW) | (1 << E);

    _delay_ms(15);                // Wait for power-up
    lcd_send_command(0x02);       // Set 4-bit mode
    lcd_send_command(0x28);       // 4-bit mode, 2 lines, 5x7 font
    lcd_send_command(0x0C);       // Display on, cursor off
    lcd_send_command(0x06);       // Increment cursor
    lcd_send_command(0x01);       // Clear display
}

void lcd_write_string(const char *str) {
    while (*str) {
        lcd_send_data(*str++);
    }
}

int main(void) {
    lcd_init();
    lcd_write_string("Hello, LCD!");

    while (1) {
        // Your main program loop
    }

    return 0;
}
```