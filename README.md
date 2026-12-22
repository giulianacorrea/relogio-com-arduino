# Relógio digital com Arduino

Relógio com hora, dia e mês em um display LCD 16x2, com números grandes e ajuste por três botões. Programado em C++ e sem módulo de relógio (RTC).

Este projeto foi criado como atividade do curso de Robótica na Educação do projeto Aranouá, uma parceria entre o IFAM e a Samsung. O objetivo principal foi ensinar, na prática, como utilizar o Arduino, explorando conceitos básicos de programação, eletrônica e montagem de circuitos.

## Como usar

| Botão | Pino | O que faz |
|---|---|---|
| Modo | 8 | Passa para o próximo ajuste: hora, minuto, mês, dia e volta para o relógio |
| + | 9 | Aumenta o valor |
| - | 10 | Diminui o valor |

Durante o ajuste, a contagem fica parada. No display, o mês aparece antes do dia. Os meses 10, 11 e 12 são mostrados como `o`, `n` e `d`, porque só há espaço para um caractere.

## Montagem

- Placa Arduino, como a Uno ou a Nano
- Display LCD 16x2 compatível com a biblioteca LiquidCrystal
- 3 botões, cada um com um resistor de pull-down (10 kΩ, por exemplo)
- Potenciômetro de 10 kΩ para o contraste do display
- Protoboard e jumpers

| Display | Arduino |
|---|---|
| RS | 2 |
| E | 3 |
| D4 | 4 |
| D5 | 5 |
| D6 | 6 |
| D7 | 7 |
| RW | GND |
| VSS | GND |
| VDD | 5 V |
| V0 | Pino do meio do potenciômetro |
| A (luz de fundo) | 5 V, com resistor de 330 Ω |
| K (luz de fundo) | GND |

Os outros dois pinos do potenciômetro vão em 5 V e GND.

Cada botão liga o pino do Arduino ao 5 V. O resistor de pull-down vai do mesmo pino ao GND.

O resistor mantém o pino em 0 V enquanto o botão está solto. O projeto de base liga os botões de outro jeito (`INPUT_PULLUP`), então não use o esquema de lá para esta parte.

## Como rodar

1. Baixe o repositório e abra `relogio_digital/relogio_digital.ino` na Arduino IDE.
2. Se a biblioteca **LiquidCrystal** não estiver instalada, instale pelo gerenciador de bibliotecas.
3. Escolha a placa e a porta e clique em **Carregar**.

## Melhorias feitas depois do curso

- O tempo passou a ser contado com `millis()` em vez de `delay()`. Em uma simulação de 24 horas, o atraso caiu de cerca de 20 minutos para menos de 1 segundo.
- Os botões respondem a toques rápidos.
- Os botões + e - não alteram mais nada fora do modo de ajuste.
- Ajustar o mês a partir do dia 31 não pula mais o mês seguinte, e o mês passou a ser ajustado antes do dia.

As melhorias foram testadas em simulação no computador, ainda não na placa.

## Limitações

- Sem um módulo RTC, o relógio perde a hora quando é desligado e pode variar um pouco com a precisão da placa.
- O ano não é guardado, então fevereiro sempre tem 29 dias.

## Créditos

O código foi passado em aula e tem como base o [Arduino Digital Clock](https://www.hackster.io/mohammadsohail0008/arduino-digital-clock-0e9c11), de Mohd Sohail, publicado sob a licença LGPL. A versão deste repositório acrescenta o dia e o mês, usa o formato de 24 horas e traz as melhorias listadas acima.
