# Estratégia de testes: Sucata GP

Decisão de quais testes valem para cada parte do projeto. Catálogo de tipos e matriz default: `~/.claude/TESTES.md`. Partes definidas em [ARCHITECTURE.md](ARCHITECTURE.md). Estratégia aprovada pelo Lucas antes da implementação.

Status: aprovada em 2026-12-25 (Lucas). Testes de entrada e capturas acrescentados em 2026-12-26, com aprovação do Lucas.

## 1. Formato da suíte
- Formato: Pirâmide com protótipo jogável
- Por quê: Regras puras concentram o cálculo e são baratas de testar; física e rede pedem teste de cena e de duas instâncias; diversão e sensação de controle só gente jogando valida. Desde 2026-12-26 isso não trava: o agente testa o funcionamento no Mac e no Nitro, e a diversão fica anotada como não testada até o Lucas ou outra pessoa jogar.

## 2. Testes por parte

Tipos possíveis: estático, unitário, componente, integração, API, contrato, E2E, aceitação, visual, desempenho, segurança, acessibilidade, migração.

| Parte | Risco principal | Tipos aplicados | Ferramenta | Roda em | Fora de escopo e motivo |
|---|---|---|---|---|---|
| Regras (`core/`) | Volta, posição, item ou pontos errados | estático, unitário | gdUnit4; sorteio de item com semente fixa | local, PR | |
| Dados (`data/`) | Veículo que vence sempre; pista diferente da cena | unitário | gdUnit4: `veiculos_test.gd` compara os 4 veículos nas 4 pistas; exportação refeita e comparada no CI | local, PR | Mede tempo calculado; equilíbrio com gente vem do playtest |
| Cenas, pistas e rivais (`game/`) | Lugar onde o veículo fica preso, rival travado | componente, integração | gdUnit4 scene runner; `pistas_test.gd` corre cada pista com 8 rivais nas 3 dificuldades, em tempo acelerado | PR | Sensação de velocidade fica com o playtest |
| Rede e salas (`net/`) | Chegada diferente, batida injusta, sala que não abre | integração, E2E | duas e quatro instâncias da Godot, 100 ms simulados (`tests/e2e/two_players.sh`) | PR (local simulado), manual entre redes | Serviço real nunca roda no PR |
| Progresso e opções (`game/save/`) | Perda do arquivo, versão antiga | integração, migração | gdUnit4 com arquivo temporário e saves antigos de `tests/fixtures/` | local, PR | |
| Entradas (`game/controls.gd`) | Ação que só responde em um aparelho, botão preso, controle que some | integração, manual | gdUnit4 com eventos simulados de teclado, mouse e controle (`tests/game/entradas_test.gd`); aparelho real com o roteiro da seção 3 | PR, manual no fim de cada marco | O CI não tem controle ligado; a sensação fica com o playtest |
| Interface (`ui/`) | Divergência do protótipo, controle inacessível | componente, visual, acessibilidade | gdUnit4 scene runner; `tests/visual/capturas.sh` gera a imagem de cada tela, comparada à mão com o aprovado; checagem manual de contraste, teclas e movimento | PR, passada manual antes do lançamento | |
| Suporte | Dado pessoal no endereço, formulário fora do ar | componente, manual | gdUnit4 confere o endereço montado; envio real em janela anônima | PR, manual antes do lançamento | O serviço externo não entra no PR |
| Arte e áudio | Licença ausente, arquivo quebrado | estático, visual | carga de todos os arquivos; `tests/visual/capturas.sh` gera os momentos principais, comparados à mão | PR, manual | Gosto fica com gente |
| Desempenho | Queda de quadros | desempenho | monitores da Godot em máquina real | manual | CI não tem placa de vídeo |
| CI e exportação | Build não abre em um dos sistemas | smoke | `tests/export.sh` gera e confere os arquivos; o CI abre o de Linux sem janela | PR (exporta), lançamento (abre em máquina real) | |
| Diversão | Jogo correto e chato | aceitação, exploratório | playtest com roteiro | fim de cada marco | Não automatizável |

"Roda em": local (pré-commit ou sob demanda), PR (CI bloqueante), deploy (smoke pós-deploy), nightly (agendado).

## 3. Testes do projeto inteiro
- Estático: gdlint + gdformat + avisos de tipagem da Godot + gitleaks, no `lefthook.yml` e no CI.
- Smoke: o projeto importa sem erro e a cena principal abre sem janela, no CI. Antes do lançamento, o build abre em máquina real nos três sistemas.
- Regressão: a suíte completa roda em todo PR. Bug corrigido entra com teste que falha antes da correção, no mesmo PR.
- Aceitação: cada história do `PRD.md` tem ao menos um teste (ou checagem manual descrita) ligado ao critério de aceite. Mapa em [Rastreabilidade](#5-rastreabilidade).
- Entradas, em todo PR: cada ação da seção 5 do [GDD](GDD.md) responde no teclado e no controle; trocar uma tecla vale na hora e depois de reabrir; trocar de aparelho no meio da partida muda os ícones; desligar o controle solta todos os botões, e religar volta a funcionar.
- Entradas, em aparelho real: no fim de cada marco, uma partida inteira só no teclado e outra só no controle, no Mac e no Windows, desligando e religando o controle no meio. Anotar o modelo do controle, o sistema e o resultado na issue do marco.
- Capturas: `tests/visual/capturas.sh` abre o jogo em janela real e salva cada tela e cada momento principal em três tamanhos de janela, com o texto normal e o maior. Toda mudança visual refaz as capturas afetadas, confere uma a uma e anota o resultado no PR. O CI não roda, porque não tem placa de vídeo.
- Exploratório: sessão de 30 a 60 minutos no Mac e no Nitro, feita pelo agente no fim de cada marco, com as perguntas da seção 13 do [GDD](GDD.md).
- Não funcionais: desempenho (monitores da Godot em máquina real; meta de 60 quadros por segundo no Mac M4 Pro e no Nitro), segurança (gitleaks + versão fixa e leitura de todo addon), acessibilidade (checagem manual: contraste, remapear teclas, reduzir movimento), compatibilidade (macOS Apple Silicon, Windows 11 e Linux x86_64).

## 4. Regras
- Cada teste no nível mais baixo que pega o defeito; sem repetir caso de borda entre níveis.
- Teste de regra de negócio nasce antes ou junto do código (TDD, `/tdd`).
- Dependência externa nunca é real nos testes automatizados de PR: usar fake, stub ou servidor de teste. Produção nunca.
- Dados de teste: arquivos fixos em `tests/fixtures/`, sem dado pessoal real.
- Flaky: corrigir ou quarentenar com issue em até 1 semana; nunca reexecutar até passar.
- Cobertura: todo arquivo de `core/` tem teste próprio (a Godot não mede linhas cobertas nesta stack). Cobertura é alarme, não meta.
- Teste visual/E2E de tela referencia o protótipo aprovado em `design/telas.md`.

## 5. Rastreabilidade

Critério completo no [PRD](PRD.md). Os arquivos de teste são planejados e ainda não existem.

| História (PRD) | Assunto | Teste(s) | Nível |
|---|---|---|---|
| US-01 | Dirigir e derrapar | `tests/core/veiculo_test.gd` | unitário |
| US-02 | Voltas e posição | `tests/core/corrida_test.gd` | unitário |
| US-03 | Itens | `tests/core/itens_test.gd` | unitário |
| US-04 | Rivais do computador | `tests/game/rivais_test.gd` | integração |
| US-05 | Jogar sozinho sem internet | `tests/game/solo_test.gd` | integração |
| US-06 | Jogar com amigos pela internet | `tests/e2e/two_players.sh` e roteiro manual | E2E e manual |
| US-07 | Quatro veículos com truque | `tests/core/veiculos_test.gd` | unitário |
| US-08 | Quatro pilotos | `tests/ui/pilotos_test.gd` e revisão manual | componente e manual |
| US-09 | Três dificuldades | `tests/core/dificuldade_test.gd` | unitário |
| US-10 | Corrida avulsa | `tests/ui/avulsa_test.gd` | componente |
| US-11 | Contra o relógio | `tests/core/tempo_test.gd` | unitário |
| US-12 | Progresso guardado | `tests/game/save_test.gd` | integração e migração |
| US-13 | Opções e acessibilidade | `tests/game/options_test.gd`, `tests/game/entradas_test.gd`, `tests/ui/options_test.gd` | integração e componente |
| US-14 | Pista do Rio de Janeiro | `tests/game/pistas_test.gd` e playtest | integração e manual |
| US-15 | Pistas da Bahia, do Amazonas e do Paraná | `tests/game/pistas_test.gd` e playtest | integração e manual |
| US-16 | Taça | `tests/core/taca_test.gd` | unitário |
| US-17 | Batalha | `tests/core/batalha_test.gd`, `tests/game/pistas_test.gd` | unitário e integração |
| US-18 | História: Taça Brasil | `tests/core/historia_test.gd`, `tests/ui/cenas_test.gd` | unitário e componente |
| US-19 | Falar com a gente | `tests/ui/suporte_test.gd` e roteiro manual | componente e manual |
| US-20 | Baixar e abrir | roteiro manual | manual |
| US-21 | Versão em inglês | `tests/ui/texts_test.gd` | componente |
| US-22 | Próximos estados | `tests/game/pistas_test.gd`, `tests/game/save_test.gd` | integração |
| US-23 | Arenas próprias | a definir com a atualização | a definir |

## 6. Comandos

```bash
godot --headless --path . -s -d res://addons/gdUnit4/bin/GdUnitCmdTool.gd --ignoreHeadlessMode -a res://tests    # unitário + componente + integração
tests/e2e/two_players.sh    # E2E, a criar na issue rede-local
tests/visual/capturas.sh    # capturas em janela real, a criar na issue arte
gdlint core net game ui tests && gdformat --check core net game ui tests    # estático
```

## 7. Pronto (Definition of Done) para PR
- [ ] Testes novos ou alterados cobrem a mudança no nível certo
- [ ] Suíte completa verde no CI
- [ ] Bug corrigido tem teste de regressão
- [ ] Ação nova ou alterada tem teste no teclado e no controle
- [ ] Mudança visual tem as capturas refeitas e conferidas
- [ ] Tela nova ou alterada tem protótipo aprovado e teste (E2E/visual/a11y) conforme a tabela da seção 2
- [ ] Este arquivo atualizado se a estratégia mudou
