# Sucata GP: DESIGN.md

Fonte única da identidade visual e dos padrões de interface. Regras do jogo ficam no [GDD](docs/GDD.md).

Status do design system: rascunho, aguardando aprovação do Lucas.

## 1. Brand
- Produto: jogo de corrida com itens e derrapagem, em veículos feitos de sucata.
- Público: de 1 a 4 pessoas, com 8 corredores na pista, no computador; quem gosta de disputa.
- Personalidade: competitivo, barulhento, orgulhoso.
- Conceito visual: adesivo de corrida colado em ferro-velho. A placa amassada cobre uma engrenagem.
- Visual do jogo: anos 90, cores fortes, metal amassado, adesivos e nitro exagerado.
- Anti-referências: carro esportivo de verdade, cromado, capacete e cogumelo, qualquer coisa que lembre a Nintendo.
- Logo, ícone, cores, fontes e regras de uso: [design/brand/README.md](design/brand/README.md)

## 2. Princípios
1. Ler a pista vem antes de enfeitar.
2. A silhueta identifica; a cor confirma.
3. Perigo aparece sempre em som e imagem.
4. O jogo é pixelado; o texto é nítido.

## 3. Imagem do jogo (proposta)

| Item | Regra |
|---|---|
| Câmera | Perspectiva, atrás e acima do veículo. Abre um pouco no nitro |
| Altura interna | 360 linhas, ampliadas por número inteiro com `nearest`. O teste de arte confirma se a imagem fica estável em velocidade |
| Texturas | Até 128 × 128, sem suavizar de perto; ao longe, versões menores para não cintilar |
| Contorno | Nenhum. A separação vem de cor forte e luz |
| Luz | Sol alto e cor saturada, com faísca e nitro exagerados |
| Formas | Poucos polígonos, metal amassado, remendo, adesivo inventado, sem marca real |
| Pista | Borda listrada, seta grande nas curvas, caixa de item sempre no mesmo desenho |

Diferença para o Últimas Férias, que usa o mesmo estilo: cor forte no lugar de fim de tarde, metal e adesivo no lugar de madeira e giz, circuito no lugar de rua.

## 4. Tokens da interface (proposta)
Valores no tema da Godot. Nenhum componente usa valor literal. Tema único, claro.

### 4.1 Cor

| Token | Valor | Uso | Contraste |
|---|---|---|---|
| `background` | `#F7F7F2` | Fundo de tela |  |
| `surface` | `#FFFFFF` | Painel e HUD |  |
| `foreground` | `#15151A` | Texto | 16,9 |
| `muted` | `#55555E` | Texto secundário | 6,8 |
| `outline` | `#15151A` | Bordas | 16,9 |
| `primary` | `#FFC400` | Ação principal, com texto `foreground` | 11,3 |
| `highlight` | `#1557D6` | Seleção e nitro, com texto branco | 6,2 |
| `danger` | `#A8321D` | Erro e perigo, com texto branco | 6,6 |
| `warning` | `#7A4F00` | Atenção | 6,6 |
| `focus-ring` | `#0B3FA8` | Foco de teclado e controle | 8,5 |

Contraste medido contra `background`, ou contra o texto indicado.

HUD sobre o jogo usa painel opaco, nunca texto solto.

### 4.2 Tipografia
Títulos em Bungee, texto e interface em Nunito. As duas têm licença OFL e acentos do português.

| Estilo | Tamanho / linha em 1080p | Fonte | Uso |
|---|---|---|---|
| `display` | 72 / 80 | Bungee | Posição final |
| `h1` | 48 / 56 | Bungee | Título de tela |
| `h2` | 32 / 40 | Bungee | Seção |
| `body` | 24 / 32 | Nunito 600 | Texto e botões |
| `caption` | 20 / 28 | Nunito 600 | Dicas e legendas |
| `code` | 40 / 48 | Nunito 700 | Código da sala |

O texto acompanha a altura da janela. A opção de tamanho vai de 100% a 150%.

### 4.3 Espaço, forma e movimento
- Escala em 1080p: 8, 16, 24, 32, 48, 64. Margem de segurança: 48.
- Raio de 8 em botão e 16 em painel. Borda de 3. Elevação é faixa sólida de 4, sem desfoque.
- Resposta de botão em 100 ms, painel em 200 ms, resultado em 400 ms.
- Com "reduzir movimento", a câmera não treme e o painel aparece sem deslizar.

### 4.4 Ícones
PNG de 16 × 16 ampliado por número inteiro, com contorno. O ícone de botão muda conforme teclado ou controle.

## 5. Componentes
Estados obrigatórios: padrão, foco, pressionado e desabilitado; carregando e erro quando houver rede.

| Componente | Variantes | Telas |
|---|---|---|
| Botão | primário, secundário, perigo | todas |
| Cartão de piloto | livre, ocupado, escolhido; cor | T02 |
| Cartão de veículo | velocidade, arrancada, curva, peso, truque | T02 |
| Cartão de pista | normal, escolhida, com melhor tempo | T03 |
| Seletor de dificuldade | fácil, médio, difícil | T03 |
| Campo de código | vazio, preenchido, erro | T04 |
| Posição e volta | normal, última volta, sentido errado | T05 |
| Item na mão | vazio, sorteando, pronto | T05 |
| Truque | recarregando, pronto | T05 |
| Alerta de golpe | direção, distância | T05 |
| Linha de resultado | posição, tempo, pontos | T06 |
| Figurinha do álbum | fechada, aberta, cena | T07 |
| Linha de tecla | normal, ouvindo, conflito | T08 |
| Diálogo e aviso | confirmação, informação, erro | todas |

## 6. Padrões
- Tudo funciona só com teclado ou só com controle. O foco começa na ação principal.
- Um botão primário por tela.
- Espera de rede mostra texto depois de 300 ms, sempre com opção de cancelar.
- Só sair no meio de corrida ou taça pede confirmação.

## 7. Acessibilidade
- Contraste mínimo de 4,5:1 em texto e 3:1 em ícone.
- Teclas configuráveis, texto ajustável, legendas, reduzir movimento.
- Item, alerta e corredor aparecem em forma, som ou número, nunca só em cor.
- Conferência manual com teclado, controle, imagem em cinza e som desligado.

## 8. Texto
- Português do Brasil, "você", frases curtas. Botão começa com verbo: "Criar sala".
- Erro diz o que houve e o que fazer: "Sala não encontrada. Confira o código com quem criou."
- Texto mora em `ui/texts.csv`, nunca na cena. O inglês entra depois, na mesma tabela.

## 9. Regras
Nenhuma tela é prototipada antes da B00 aprovada, nem implementada sem protótipo aprovado ([design/telas.md](design/telas.md)). Mudança em token ou componente atualiza este arquivo no mesmo PR.

## Histórico
- 2026-12-25: marca escolhida pelo Lucas; primeira versão deste documento.
