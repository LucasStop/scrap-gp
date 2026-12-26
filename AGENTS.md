# Sucata GP

Contexto do projeto para a CLI de IA. Regras globais em `~/.claude/CLAUDE.md` valem; aqui só o específico do repo. `CLAUDE.md` e `GEMINI.md` são symlinks para este arquivo.

## O que é
Jogo de corrida com itens e derrapagem, em veículos feitos de sucata, com 8 corredores e até 4 amigos online. Primeiro lançamento: 4 pistas do Brasil, 5 modos e história da Taça Brasil, só em português. Regras em docs/GDD.md.
Perfil: jogo · Stack: Godot 4.7.2 (GDScript tipado) (ver `.projeto.yml`)

## Documentação (ler antes de mexer)
- [docs/PRD.md](docs/PRD.md): problema, histórias e critérios de aceite
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): partes do sistema e decisões (ADR em docs/adr/)
- [docs/TESTING.md](docs/TESTING.md): quais testes valem para cada parte e como rodar
- [DESIGN.md](DESIGN.md): design system
- [design/telas.md](design/telas.md): inventário de telas e aprovação

## Regras de fluxo
- Mudança de comportamento atualiza PRD/ARCHITECTURE/TESTING no mesmo PR.
- Teste no nível certo conforme `docs/TESTING.md`; bug corrigido ganha teste de regressão.
- Estratégia de testes e arquitetura precisam de "aprovado em AAAA-MM-DD" (Lucas) antes da implementação.
- Perfil jogo: `docs/GDD.md` define as regras do jogo; número de balanceamento mora em dado, nunca espalhado no código.
- Arte: original editável em `art/`, exportado em `assets/`. Todo arquivo de terceiro ou gerado por IA entra em `docs/ASSETS.md` com origem, licença e uso de IA no mesmo PR. Só entra asset que permita redistribuição.
- Protótipo antes da produção (Lucas, 2026-12-26): o protótipo cinza (histórias do marco P) é testado pelo agente no Mac e no Nitro, com o resultado na issue #9. O teste do Lucas é bem-vindo e não trava. Antes de o teste do agente passar, nenhuma história dos marcos V, L ou D é programada.
- Protótipo cinza (blocos sem arte, sem menu) não conta como tela. Menu, HUD, lobby e opções contam: precisam da B00 e de protótipo `aprovada` em `design/telas.md`.
- Regra do jogo não depende de cena nem de rede; efeito visual nunca altera o estado do jogo.

## Comandos
- Instalar: `uv tool install --python 3.11 gdtoolkit==4.8.0 && lefthook install`
- Dev: `godot --path .`
- Build: `tests/export.sh macOS` (ou `Windows`, `Linux`), a criar na issue `esqueleto`
- Testes: `godot --headless --path . -s -d res://addons/gdUnit4/bin/GdUnitCmdTool.gd --ignoreHeadlessMode -a res://tests` · E2E: `tests/e2e/two_players.sh`, a criar na issue `rede-local`
- Lint/typecheck: `gdlint core net game ui tests && gdformat --check core net game ui tests`

## Convenções
- Godot 4.7.2 fixa: não abrir o projeto em outra versão (a engine reescreve arquivos). GDScript com tipo em toda variável, parâmetro e retorno.
- Pastas: `core/` (regras puras, sem nó de cena), `data/` (pistas, veículos e itens), `net/` (única que conhece o transporte), `game/` (cenas), `ui/`, `tests/`, `addons/` (terceiros, versão fixa, não editar).
- Commitar `project.godot`, `.tscn`, `.tres`, `.import` e `.uid`; nunca `.godot/`. Rodar `godot --headless --path . --import` depois de clonar.
- Addon roda código no editor: ler antes de instalar e registrar versão no ADR.
- `export_presets.cfg` vai para o git sem credencial; senha de assinatura fica fora.
- Mudança em veículo só entra com `veiculos_test.gd` verde; mudança em pista, com a exportação refeita e `pistas_test.gd` verde.
- Pista nova é arquivo novo em `data/`, sem código próprio.
- Quem hospeda decide batida, item, truque, posição e chegada. O convidado envia comando, nunca resultado.
- Ângulo em graus nos dados e nos documentos, radiano só na chamada da engine.

## Notas do projeto
- Item marcado **(proposta)** no GDD é ponto de partida aceito pelo Lucas: seguir, e mudar só com resultado de protótipo e atualização do GDD.
- Nada que lembre a Nintendo em nome, item, som, personagem ou pista.
- Rival do computador segue as mesmas regras e não ganha velocidade por estar atrás.
- O `pixel_view.gd` do Templo Torto não serve aqui, porque a câmera é em perspectiva.
- As variáveis `EOS_*` são do cadastro deste jogo na Epic. Valor real nunca entra no git nem em log. Jogar sozinho não depende delas.
- Marca, logo e arte não são MIT: ver `LICENSE-ASSETS.md`.
