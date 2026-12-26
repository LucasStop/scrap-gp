# Sucata GP

Jogo de corrida com itens e derrapagem, em veículos feitos de sucata, com 8 corredores e até 4 amigos online. Em inglês, Scrap GP. Do estúdio Draft Take.

Estado: em planejamento, ainda sem código.

## Documentação
| Documento | Para quê |
|---|---|
| [docs/GDD.md](docs/GDD.md) | Regras, pistas, veículos, itens e números |
| [docs/PRD.md](docs/PRD.md) | Problema, solução, histórias e critérios de aceite |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Partes do sistema, dados, segurança, deploy |
| [docs/TESTING.md](docs/TESTING.md) | Testes por parte, comandos e definição de pronto |
| [docs/adr/](docs/adr/) | Decisões de arquitetura |
| [DESIGN.md](DESIGN.md) | Design system (tokens, componentes, regras) |
| [design/telas.md](design/telas.md) | Telas, protótipos e status de aprovação |

Perfil: jogo · Stack: Godot 4.7.2 (GDScript tipado)

## Requisitos
- Godot 4.7.2
- [uv](https://docs.astral.sh/uv/) e [lefthook](https://lefthook.dev) para as checagens

## Começando
```bash
uv tool install --python 3.11 gdtoolkit==4.8.0 && lefthook install
cp .env.example .env   # só para jogar online; nunca commitar .env
godot --path .
```

## Testes
```bash
godot --headless --path . -s -d res://addons/gdUnit4/bin/GdUnitCmdTool.gd --ignoreHeadlessMode -a res://tests
gdlint core net game ui tests && gdformat --check core net game ui tests
```
Detalhes em [docs/TESTING.md](docs/TESTING.md).

## Contribuindo
- Trabalho começa numa issue; branch criada pela issue (`N-slug`).
- PR com `Closes #N`, título em Conventional Commits (`tipo(escopo): resumo`).
- UI: protótipo aprovado em `design/telas.md` antes de implementar.

## Licença
Código sob MIT: [LICENSE](LICENSE). Arte, marca e nome são reservados: [LICENSE-ASSETS.md](LICENSE-ASSETS.md).
