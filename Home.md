# Формат команды

<table>
  <tr align="center">
    <td><b>Адрес перехода</b></td>
    <td><b>Тип перехода</b></td>
    <td colspan="2"><b>Приемник результата</b></td>
    <td colspan="2"><b>Источник операнда</b></td>
    <td colspan="2", width="15%"><b>Функция АЛУ</b></td>
    <td width="9%"><b>A</b></td>
    <td width="9%"><b>B</b></td>
    <td width="9%"><b>D</b></td>
      
  </tr>
  <tr align="center">
    <td>R7-R0</td>
    <td>P3-P0</td>
    <td>MS2</td>
    <td>I8-I6</td>
    <td>MS1</td>
    <td>I2-I0</td>
    <td>C0</td>
    <td>I5-I3</td>
    <td>A3-A0</td>
    <td>B3-B0</td>
    <td>D3-D0</td>
  </tr>
  <tr align="center">
    <td>8 bits</td>
    <td>4 bits</td>
    <td>1 bit</td>
    <td>3 bits</td>
    <td>1 bit</td>
    <td>3 bits</td>
    <td>1 bit</td>
    <td>3 bits</td>
    <td>4 bits</td>
    <td>4 bits</td>
    <td>4 bits</td>
  </tr>
</table>

__Тип перехода__
<center>
<table width="100%">
  <tr align="center">
    <td colspan="4"><b>Код инструкции перехода</b></td>
    <td rowspan="2"><b>Тип перехода</b></td>
  </tr>
  <tr align="center" >
    <td>P3</td>
    <td>P2</td>
    <td>P1</td>
    <td>P0</td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td align="left">Переход на адрес из регистра микрокоманд, если <i>Z = 0</i></td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td align="left">Переход на адрес из регистра микрокоманд</td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td align="left">Продолжить (переход на следующий адрес)</td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td align="left">Переход на адрес, формуриуемый клавишным регистром адреса</td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td align="left">Переход к подпрограмме, если <i>Z = 0</i></td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td align="left">Переход к подпрограмме</td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td align="left">Возврат из подпрограммы</td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td align="left">Переход по стеку</td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td align="left">Окончить цикл и вытолкнуть из стека, если <i>Z = 1</i></td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td align="left">Загрузить стек и продолжить</td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td align="left">Вытолкнуть из стека и продолжить</td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td align="left">Окончить цикл и вытолкнуть из стека, если <i>C4 = 1</i></td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td align="left">Переход на адрес из регистра микрокоманд, если <i>Z = 1</i></td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td align="left">Переход на адрес из регистра микрокоманд, если <i>F3 = 1</i></td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td align="left">Переход на адрес из регистра микрокоманд, если <i>OVR = 1</i></td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td align="left">Переход на адрес из регистра микрокоманд, если <i>C4 = 1</i></td>
  </tr>
</table>
</center>

__Приемник результата__
<div align="center">
<table>
  <tr align="center">
    <td colspan="3"><b>Двоичный код, задающий приемник результата</b></td>
    <td colspan="2"><b>Регистровое ЗУ</b></td>
    <td colspan="2"><b>Регистр Q</b></td>
    <td rowspan="2"><b>Выход Y ЦПЭ</b></td>
  </tr>
  <tr align="center">
    <td>I8</td>
    <td>I7</td>
    <td>I6</td>
    <td>Сдвиг</td>
    <td>Загрузка</td>
    <td>Сдвиг</td>
    <td>Загрузка</td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
    <td>F -> Q</td>
    <td>F</td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
    <td>F</td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>-</td>
    <td>F -> B</td>
    <td>-</td>
    <td>-</td>
    <td>A</td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>-</td>
    <td>F -> B</td>
    <td>-</td>
    <td>-</td>
    <td>F</td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>Вправо</td>
    <td>F/2 -> B</td>
    <td>Вправо</td>
    <td>Q/2 -> Q</td>
    <td>F</td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>Вправо</td>
    <td>F/2 -> B</td>
    <td>-</td>
    <td>-</td>
    <td>F</td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>Влево</td>
    <td>2F -> B</td>
    <td>Влево</td>
    <td>2Q -> Q</td>
    <td>F</td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>Влево</td>
    <td>2F -> B</td>
    <td>-</td>
    <td>-</td>
    <td>F</td>
  </tr>
</table>
</div>

__Тип сдвига__
<table>
  <tr align="center">
    <td colspan="2">Код</td>
    <td rowspan="2" width="45%">Сдвиг вправо</td>
    <td rowspan="2" width="45%">Сдвиг влево</td>
  </tr>
  <tr align="center">
    <td>MS2</td>
    <td>MS1</td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>0</td>
    <td>Сдвиг 4-разрядного слова, с вводом лог 0 в старшие разряды РОН и Q</td>
    <td>Сдвиг 4-разрядного слова, с вводом лог 0 в младшие разряды РОН и Q</td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>1</td>
    <td>Циклический сдвиг 4-разрядного слова (РОН и Q)</td>
    <td>Циклический сдвиг 4-разрядного слова (РОН и Q)</td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>0</td>
    <td>Циклический сдвиг 8-разрядного слова {РОН, Q}</td>
    <td>Циклический сдвиг 8-разрядного слова {РОН, Q}</td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>1</td>
    <td>Арифметический сдвиг 8-разрядного слова вправо с вводом знакового разряда в старший разряд РОН</td>
    <td>Арифметический сдвиг 8-разрядного слова влево с вводом 0 в младший разряд Q</td>
  </tr>
</table>

***

:heavy_exclamation_mark:
**Замечание к арифметическому сдвигу 8-разрядного слова влево. Эмулятор в лаборатории реализует данную функцию неправильно. Вместо 0 вводится 1. Эмулятор в данном проекте является эмулятором эмулятора в лаборатории, поэтому тоже вводит 1**:heavy_exclamation_mark:

***

__Источник операндов__
<table>
  <tr align="center">
    <td colspan="3"><b>Микрокоманда выбора источника операнда</b></td>
    <td colspan="2"><b>Источник операнда</b></td>
  </tr>
  <tr align="center">
    <td>I2</td>
    <td>I1</td>
    <td>I0</td>
    <td><b>R</b></td>
    <td><b>S</b></td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>A</td>
    <td>Q</td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>A</td>
    <td>B</td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>Q</td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>B</td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>A</td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>D</td>
    <td>A</td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>D</td>
    <td>Q</td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>D</td>
    <td>0</td>
  </tr>
</table>

__Операции АЛУ__
<table>
  <tr align="center">
    <td colspan="3"><b>Микрокоманда выбора операции</b></td>
    <td colspan="2" rowspan="2"><b>Операция АЛУ</b></td>
  </tr>
  <tr align="center">
    <td>I5</td>
    <td>I4</td>
    <td>I3</td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>R + S + C0</td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>S - R - 1 + C0</td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>R - S - 1 + C0</td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>R or S</td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>R and S</td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>!R and S</td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>R xor S</td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>!(R xor S)</td>
  </tr>
</table>