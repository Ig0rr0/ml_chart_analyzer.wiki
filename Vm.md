```
#define F_CPU 16000000UL // Частота работы микроконтроллера (16 МГц)
#include <avr/io.h>
#include <util/delay.h>
#include <stdlib.h>
#include <stdio.h>

#define ADC_VREF_TYPE 0x40 // Внутренний источник опорного напряжения с аналогового входа AVCC

// Функция инициализации АЦП
void adc_init() {
    ADMUX = (1 << REFS0); // Выставляем опорное напряжение AVCC (5V)
    ADCSRA = (1 << ADEN) | (1 << ADPS2) | (1 << ADPS1); // Включаем АЦП и устанавливаем предделитель на 64
}

// Функция измерения напряжения
uint16_t adc_read(uint8_t adc_channel) {
    ADMUX = (ADMUX & 0xF0) | (adc_channel & 0x0F); // Выбираем аналоговый канал
    ADCSRA |= (1 << ADSC); // Начинаем преобразование
    while (ADCSRA & (1 << ADSC)); // Ждем завершения преобразования
    return ADC; // Возвращаем результат измерения
}

// Функция для инициализации ЖК-дисплея
void lcd_init() {
    // Реализуйте инициализацию ЖК-дисплея здесь
}

// Функция для вывода числа на ЖК-дисплей
void lcd_print(uint16_t value) {
    char buffer[10];
    itoa(value, buffer, 10); // Преобразуем число в строку
    // Реализуйте вывод строки на ЖК-дисплей здесь
}

int main(void) {
    uint16_t adc_value;
    
    adc_init();
    lcd_init();
    
    while (1) {
        adc_value = adc_read(0); // Измеряем напряжение на аналоговом пине 0
        lcd_print(adc_value); // Выводим значение на ЖК-дисплей
        
        _delay_ms(500); // Ждем 0.5 секунды перед следующим измерением
    }
    
    return 0;
}
```