# Genius Arduino

Implementação do clássico jogo de memória **Genius** (Simon) para Arduino — duas versões com dificuldade progressiva e efeitos sonoros.

## Sobre o jogo

O Genius é um jogo de memória em que o jogador deve repetir sequências crescentes de luzes e sons sem errar. Excelente para aprender lógica de programação, uso de vetores (arrays) e controle de hardware com Arduino.

## Versões

| Versão | Arquivo | Descrição |
|--------|---------|-----------|
| 1.0 | `ver 1.0/genius_arduino.ino` | Versão inicial — sequência de até 32 rodadas |
| 2.0 | `ver 2.0/genius.ino` | Versão melhorada — dificuldade progressiva, efeito campeão |

## Hardware necessário

| Componente | Quantidade |
|------------|-----------|
| Arduino Uno (ou compatível) | 1 |
| LED verde | 1 |
| LED vermelho | 1 |
| LED azul | 1 |
| LED amarelo | 1 |
| Botão (push button) | 4 |
| Buzzer passivo | 1 |
| Resistor 220Ω | 4 |
| Resistor 10kΩ | 4 |
| Protoboard + jumpers | — |

## Pinagem (versão 2.0)

| Pino | Componente |
|------|-----------|
| 2 | LED verde |
| 3 | LED vermelho |
| 4 | LED azul |
| 5 | LED amarelo |
| 6 | Buzzer |
| 8 | Botão 1 (verde) |
| 9 | Botão 2 (vermelho) |
| 10 | Botão 3 (azul) |
| 11 | Botão 4 (amarelo) |
| A0 | Seed aleatório (sem conexão) |

## Diagramas do circuito

Os diagramas elétricos estão na pasta de cada versão:

- `ver 1.0/diagrama elétrico.png`
- `ver 2.0/diagrama full.png` — versão completa
- `ver 2.0/diagrama half.png` — versão simplificada
- `ver 2.0/diagrama tinkercad.png` — simulação Tinkercad

## Como usar

1. Abra o arquivo `.ino` na **Arduino IDE**
2. Selecione a placa: **Arduino Uno**
3. Selecione a porta COM correta
4. Clique em **Carregar** (Upload)
5. Monte o circuito conforme o diagrama
6. Pressione o botão de reset para iniciar

## Notas da versão 2.0

- Dificuldade aumenta a partir da **8ª rodada** (sequência mais rápida)
- Máximo de **15 rodadas** — vencer reproduz a melodia do Super Mario!
- Usa `INPUT_PULLUP` nos botões (mais estável que `INPUT` com resistor externo)
- Buzzer no pino 6 (versão 1.0 usava pino 7)

## Desenvolvido por

**Leandro Oliveira Moraes**

---

*Baseado no projeto educacional de [Professor José de Assis](https://roboticapratica.com.br/)*
