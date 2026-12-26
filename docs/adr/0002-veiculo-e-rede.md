# ADR 0002: Veículo e rede

- Status: aceita, aprovada em 2026-12-25 (Lucas)
- Data: 2026-12-25

## Contexto
Oito veículos andam a mais de 20 m/s, batem e trocam itens. Com 100 ms de atraso, um veículo já andou mais de 2 metros. A física da engine não garante resultado igual em computadores diferentes. O plano longo prevê muitas pistas, então pista nova não pode exigir código.

## Decisão
1. O veículo é conta de `core/`, em passo fixo, sobre uma superfície exportada da cena: altura, piso e muros.
2. Batida entre veículos é conta simples entre círculos, com peso. Ninguém para nem gira por causa dela.
3. Cada um prevê o próprio veículo. Quem hospeda decide todo o resto e corrige.
4. Os outros veículos aparecem em posição estimada para o presente, a partir do último estado.
5. Acerto de item vale pela posição em quem hospeda, com aviso antes, para ninguém ser pego de surpresa.
6. Ordem de chegada sai do passo da simulação, nunca do relógio de cada computador.

## Alternativas consideradas
- **Veículo da engine (`VehicleBody3D`):** simula suspensão de verdade, difícil de deixar divertido e de prever em rede.
- **Pista como linha, igual ao Últimas Férias:** mais simples, mas não serve para arena, atalho e ré.
- **Cada um decide o próprio veículo:** esconde o atraso, mas dois computadores podem discordar de uma batida. É o plano B.

## Como confirmar
Protótipo cinza com quatro instâncias e quatro rivais, a 100 ms, em cinco corridas seguidas. Aprovado quando a correção do próprio veículo não passa de 0,5 m fora de batida, não passa de 1,5 m em batida, e a ordem de chegada é igual em todos. Se falhar, cada um passa a decidir o próprio veículo, com quem hospeda conferindo limites. É aceitável porque só amigos jogam juntos. A troca pede aprovação do Lucas.

## Consequências
- **Positivas:** corrida inteira testável sem cena; rivais e fantasma usam a mesma conta; pista nova é só arquivo.
- **Negativas:** sem laço completo nem parede dirigível, porque a superfície tem uma altura por ponto; ponte sobre a própria pista pede uma segunda camada na grade.
