# Assets: Sucata GP

Lista de produção e registro de origem. Arquivo sem linha aqui não entra no jogo. A coluna IA alimenta a declaração exigida por itch.io e Steam.

Regra: só entra em repositório público o que permite redistribuição do arquivo.

## Onde cada coisa é feita

| Tipo | Ferramenta | Original | No jogo |
|---|---|---|---|
| Pilotos, veículos, itens e cenários | Blockbench | `art/models/*.bbmodel` | `assets/models/*.glb` |
| Paleta e peças da interface | Pixelorama | `art/ui/*.pxo` | `assets/ui/*.png` |
| Montagem das pistas | Editor da Godot | `game/pistas/*.tscn` | o mesmo arquivo |
| Efeitos sonoros | A decidir na issue de áudio; o Templo Torto usa Earshot | `art/audio/` | `assets/audio/sfx/` |
| Música | A decidir na issue de áudio; o Templo Torto usa ACE-Step | pedido em texto, anotado aqui | `assets/audio/music/` |
| Logo e ícone | SVG gerado por script | `design/brand/` | `assets/ui/` |

## Lista de produção
Status: aprovado em 2026-12-25 (Lucas).

| ID | Nome | Tipo | Marco | Estado |
|---|---|---|---|---|
| A01 | Quatro pilotos, com cores | personagem | fatia | a fazer |
| A02 | Quatro veículos | objeto | fatia | a fazer |
| A03 | Oito itens e caixa | objeto | fatia | a fazer |
| A04 | Rio de Janeiro | cenário | fatia | a fazer |
| A05 | Bahia | cenário | lançamento | a fazer |
| A06 | Amazonas | cenário | lançamento | a fazer |
| A07 | Paraná | cenário | lançamento | a fazer |
| A08 | Muros e placas das arenas | cenário | lançamento | a fazer |
| A09 | Figurinhas da história | ilustração | lançamento | a fazer |

## Origem e licença

| Arquivo | Autor / fonte | Licença | IA | Alterações |
|---|---|---|---|---|
| `design/brand/logo-*`, `design/brand/icone*` | Claude (IA), escolha de Lucas Stopinski | reservada, ver `LICENSE-ASSETS.md` | sim | nenhuma |
| `design/brand/fonte/Bungee-Regular.ttf` | Bungee, Google Fonts | SIL OFL 1.1 | não | nenhuma |
