# Guia de marca: Sucata GP

Status: aprovada em 2026-12-25 (Lucas).

Em português: **Sucata GP**. Em inglês: **Scrap GP**. Estúdio: **Draft Take**.

## Conceito
- **Produto:** jogo de corrida com itens e derrapagem, em veículos feitos de sucata.
- **Público:** de 1 a 4 pessoas, com 8 corredores na pista, no computador; quem gosta de disputa.
- **Personalidade:** competitivo, barulhento, orgulhoso.
- **Ideia central:** adesivo de corrida colado em ferro-velho. A placa amassada cobre uma engrenagem.
- **Visual do jogo:** anos 90, cores fortes, metal amassado, adesivos e nitro exagerado.
- **Evitar:** carro esportivo de verdade, cromado, capacete e cogumelo, qualquer coisa que lembre a Nintendo.

## Logo

| Arquivo | Uso |
|---|---|
| `logo-pt.svg`, `logo-pt.png` | Versão completa em português |
| `logo-en.svg`, `logo-en.png` | Versão completa em inglês, com o mesmo desenho |
| `logo-pt-uma-cor.svg`, `logo-en-uma-cor.svg` (e PNG) | Uma cor só: impressão, carimbo, marca d'água |
| `icone.svg`, `icone.png`, `icone-32.png` | Versão reduzida: GP na placa amassada. Aplicativo, avatar, janela |

- **Regra própria:** GP fica sempre dentro da engrenagem, acima da placa; no texto corrido, depois do nome.
- **Área livre:** 5% da largura do logo em todos os lados.
- **Tamanho mínimo:** logo completo com 240 px de largura; abaixo disso, usar o ícone.
- **Fundos:** branco, claro ou cinza médio. Não usar sobre preto, amarelo ou azul da marca. Sobre cena do jogo ou fundo escuro, pôr uma chapa clara atrás.
- **Dentro do jogo:** usar o PNG. A Godot pode não desenhar os filtros e recortes do SVG.
- **Origem:** gerado por `draft-take/ferramentas/`, fora deste repositório. O SVG daqui é o mestre.

## Cores

| Nome | Cor | Função |
|---|---|---|
| amarelo | `#FFC400` | placa, GP, destaque |
| preto | `#15151A` | contorno e texto |
| azul | `#1E6BFF` | engrenagem, nitro |
| ferrugem | `#C8452D` | apoio: metal velho e perigo; não aparece no logo |
| branco | `#F7F7F2` | bandeira quadriculada e texto claro |

Contraste medido. Texto pequeno pede pelo menos 4,5; texto grande e ícone, 3.

| Texto | Fundo | Contraste | Uso |
|---|---|---|---|
| preto | amarelo | 11,3 | qualquer texto |
| branco | preto | 16,9 | qualquer texto |
| amarelo | preto | 11,3 | qualquer texto |
| branco | azul | 4,2 | só texto grande e ícone |
| branco | ferrugem | 4,4 | só texto grande e ícone |

## Fontes
- **Título e logo:** Bungee, em `fonte/Bungee-Regular.ttf`, licença OFL em `fonte/OFL.txt`. Tem os acentos do português. Só em títulos curtos.
- **Texto e interface:** Nunito (proposta), licença OFL, a mesma do Templo Torto. Entra em `assets/fonts/` quando a interface começar.

## Tom de voz
Frases curtas, em português do Brasil, com "você". Humor na situação, nunca contra quem joga. Erro diz o que houve e o próximo passo.

| Momento | Exemplo |
|---|---|
| Vitória | O sofá venceu. Respeitem o sofá. |
| Último lugar | Último, mas com estilo. E com um item forte. |
| Largada | Motor ligado. Freio, talvez. |

## Usos proibidos
- Esticar, girar, trocar cores ou refazer o nome com outra fonte.
- Acrescentar brilho, degradê ou sombra que não esteja no desenho.
- Usar a versão completa em tamanho de ícone.
- Misturar o nome em português com o desenho em inglês, ou o contrário.

## Loja
Capas e imagens da Steam e do itch.io dependem de cenas do jogo e ficam para uma issue própria. O logo vai sobre arte do jogo, sem frase de propaganda. A capa pequena usa logo grande e, no máximo, um personagem.

## Uso de IA
Logo e ícone foram desenhados por IA (Claude, em SVG) e escolhidos por Lucas Stopinski. Isso entra em `docs/ASSETS.md` e na declaração da Steam.
