```
#include <avr/io.h>
#include <util/delay.h>

// Макросы для управления выводами дисплея
#define LCD_DATA_PORT    PORTC
#define LCD_DATA_DDR     DDRC
#define LCD_CONTROL_PORT PORTB
#define LCD_CONTROL_DDR  DDRB

#define LCD_RS_PIN       PB0
#define LCD_RW_PIN       PC2
#define LCD_E_PIN        PB2
#define LCD_DB4_PIN      PC4
#define LCD_DB5_PIN      PC5
#define LCD_DB6_PIN      PC6
#define LCD_DB7_PIN      PC7

// Функция для отправки полубайта на дисплей
void LCD_send_half_byte(uint8_t half_byte) {
    // Посылаем старшие 4 бита
    LCD_DATA_PORT &= ~(1 << LCD_DB4_PIN) & ~(1 << LCD_DB5_PIN) & ~(1 << LCD_DB6_PIN) & ~(1 << LCD_DB7_PIN);
    LCD_DATA_PORT |= (half_byte & 0x0F) << LCD_DB4_PIN;
    
    // Подаем импульс строба
    LCD_CONTROL_PORT |= (1 << LCD_E_PIN);
    _delay_us(1);
    LCD_CONTROL_PORT &= ~(1 << LCD_E_PIN);
    _delay_us(100); // Время удержания строба
}

// Функция для отправки байта на дисплей
void LCD_send_byte(uint8_t data) {
    // Отправляем старший полубайт
    LCD_send_half_byte(data >> 4);
    
    // Отправляем младший полубайт
    LCD_send_half_byte(data);
}

// Функция для отправки команды на дисплей
void LCD_send_command(uint8_t command) {
    LCD_CONTROL_PORT &= ~(1 << LCD_RS_PIN); // Устанавливаем RS в 0 (команда)
    LCD_CONTROL_PORT &= ~(1 << LCD_RW_PIN); // Устанавливаем RW в 0 (запись)
    LCD_send_byte(command);
}

// Функция для отправки данных на дисплей
void LCD_send_data(uint8_t data) {
    LCD_CONTROL_PORT |= (1 << LCD_RS_PIN); // Устанавливаем RS в 1 (данные)
    LCD_CONTROL_PORT &= ~(1 << LCD_RW_PIN); // Устанавливаем RW в 0 (запись)
    LCD_send_byte(data);
}

// Функция инициализации дисплея
void LCD_init() {
    // Устанавливаем все выводы как выходы
    LCD_DATA_DDR |= (1 << LCD_DB4_PIN) | (1 << LCD_DB5_PIN) | (1 << LCD_DB6_PIN) | (1 << LCD_DB7_PIN);
    LCD_CONTROL_DDR |= (1 << LCD_RS_PIN) | (1 << LCD_RW_PIN) | (1 << LCD_E_PIN);

    // Ждем 15 мс (требуется для стабилизации дисплея при включении)
    _delay_ms(15);

    // Инициализация в 4-х битном режиме
    LCD_send_half_byte(0x03);
    _delay_ms(4.1);
    LCD_send_half_byte(0x03);
    _delay_us(100);
    LCD_send_half_byte(0x03);
    _delay_us(100);
    LCD_send_half_byte(0x02);
    
    // Конфигурируем дисплей (4-х битный режим, 2 строки, 5x8 точек)
    LCD_send_command(0x28);
    
    // Включаем дисплей, выключаем курсор и мигание
    LCD_send_command(0x0C);
    
    // Очищаем дисплей и сдвигаем курсор в начало
    LCD_send_command(0x01);
    _delay_ms(2);
    
    // Устанавливаем режим адресации на инкремент
    LCD_send_command(0x06);
}

// Функция для отправки строки на дисплей
void LCD_send_string(const char* str) {
    while (*str) {
        LCD_send_data(*str);
        str++;
    }
}

int main() {
    // Инициализируем дисплей
    LCD_init();

    // Отправляем строку на дисплей
    LCD_send_string("Hello, World!");

    while (1) {
        // Ваш основной код здесь (если нужно)
    }

    return 0;
}
```