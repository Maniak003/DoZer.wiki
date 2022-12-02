# Инструкция по сборке.

**Настройки модуля bluetooth jdy-19**

`AT+BAUD0` -- Скорость обмена 115200.

`AT+NAMEDoZer` -- Имя bluetooth устройства, по этому имени выполняется поиск из android app, при нажатии кнопки Scan из окна настроек.

`AT+ADDVIN0` -- Интервал опроса -- 1 сек.

**Настройки модуля FSC BT-691**

`AT+NAME=DoZer` -- Имя bluetooth устройства, по этому имени выполняется поиск из android app, при нажатии кнопки Scan из окна настроек.

`AT+ADVIN=10000` -- Интервал опроса в состоянии ожидания -- 10 сек.

`AT+LPM=1` -- Автоматический переход в режим энергосбережения.

Сигнал "status" снимается с пина PIO11.

<b>Тонкие настройки.</b><br>
1.При использовании кристаллов с низким световыходом, может потребоваться уменьшить Vref. Для правильного вычисления температуры, в main.h потребуется указать актуальное значение Vref, для этого служить define ADC_REF_VOLTAGE.
Например так: #define ADC_REF_VOLTAGE 2.8f<br>
2. В случае замены FC60035 на FJ60035 или использования сборки Micropixel SC-14x25c-SiPM-T, может потребоваться изменить задержку срабатывания измерения. Нужно, что бы окончание времени измерения было близко по времени набора максимального значения импульса. Для NaI(Tl) + FC60035 -- Sampling Time для ADC2, оптимальным будет 3.5 cycles, для Micropixel SC-14x25c-SiPM-T, при Vref 1.8v -- 24.5 cycles.<br>
3. Если не устраивает долгое (до 2 мин.) время подключения/сканирования bluetooth FSC BT-691, можно уменьшить интервал опроса в состоянии ожидания для bt модуля. Важно понимать, что при этом возрастет общий ток потребления.

**Принципиальная схема.**

[[https://github.com/Maniak003/DoZer/blob/main/picture/SC-STM32L412K8.png]]

Плата изготовлена методом ЛУТ на двухстороннем стеклотекстолите с медью 35 um.

[[https://github.com/Maniak003/DoZer/blob/main/picture/IMG_20210530_200147.jpg]]
[[https://github.com/Maniak003/DoZer/blob/main/picture/IMG_20210530_200202.jpg]]

Подключение bluetooth модуля JDY-19.
[[https://github.com/Maniak003/DoZer/blob/main/picture/DoZer_JDY-19.png]]

Подключение bluetooth модуля FSC-BT691.
[[https://github.com/Maniak003/DoZer/blob/main/Documents/DoZer_FSC-BT691.png]]

Подключение SiPM.
[[https://github.com/Maniak003/DoZer/blob/main/picture/DoZer_SiPM.png]]

ВНИМАНИЕ!!! SiPM серии microFC категорически запрещается промывать чистым спиртом. Спирт растворяет защитный слой. В случае загрязнения достаточно протереть.

ВНИМАНИЕ!!! SiPM подключается к прибору в обратной полярности, в случае ошибки, с высокой вероятностью будет выведен из строя вход АЦП STM32L412.

Анод (pin 1, sipm) подключается ко входу компаратора и АЦП, катод (pin 3, sipm), к высокому напряжению. Все подключения выполнять при отключенном питании.

<b>Пример сборки SiPM и кристалла.</b>

Размещаем SiPM на медной фольге.
[[https://github.com/Maniak003/DoZer/blob/main/picture/IMG_20210425_131545.jpg]]

Наносим иммерсионную житкость.
[[https://github.com/Maniak003/DoZer/blob/main/picture/IMG_20210425_131629.jpg]]

Так должно получиться.
[[https://github.com/Maniak003/DoZer/blob/main/picture/IMG_20210425_132600.jpg]]

**Аккумулятор который отлично подходит под размер корпуса.**
[[https://github.com/Maniak003/DoZer/blob/main/picture/IMG_20211003_150513.jpg]]
[[https://github.com/Maniak003/DoZer/blob/main/picture/IMG_20211003_150646.jpg]]