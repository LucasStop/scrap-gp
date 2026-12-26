# Arquitetura: Sucata GP

Visão das partes do sistema e de como se conectam. Cada parte aqui ganha uma linha em [TESTING.md](TESTING.md). Decisões difíceis de reverter viram ADR em [adr/](adr/). Telas em [../design/telas.md](../design/telas.md).

Status: aprovado em 2026-12-25 (Lucas).

## 1. Contexto
- **O que o sistema faz:** jogo de corrida para computador. Sozinho, roda sem internet. Online, uma pessoa hospeda e até três entram; o computador completa oito. Regras no [GDD](GDD.md).
- **Quem usa e quem integra:** jogadores; Epic Online Services (EOS) para salas; um formulário externo para suporte; loja de jogos.
- **Restrições:** orçamento zero até a Steam, uma pessoa desenvolvendo, repositório público, Mac, Windows e Linux.

## 2. Partes do sistema

| Parte | Responsabilidade | Tecnologia | Pasta | Depende de | Dado sensível? |
|---|---|---|---|---|---|
| Regras | Veículo, corrida, itens, truques, rivais, taça, batalha, história | GDScript puro, sem nó de cena | `core/` | nada | não |
| Dados | Pistas, veículos, itens, dificuldades | Recursos `.tres` em texto | `data/` | Regras | não |
| Partida | Pista, personagens, câmera, efeitos | Cenas da Godot | `game/` | Regras, Dados, Rede | não |
| Rede | Criar e entrar em sala, transportar mensagens, avisar queda | Multiplayer da Godot, netfox, ENet, EOSG | `net/` | EOS | identificador do aparelho, IP |
| Interface | Menu, escolha, sala, HUD, resultado, cenas, opções | `Control`, textos em `ui/texts.csv` | `ui/` | Rede, Regras, Progresso | não |
| Progresso e opções | Ler e gravar arquivos locais, converter versão antiga | JSON e `ConfigFile` | `game/save/` | Regras | não |
| Suporte | Abrir o formulário no navegador, com jogo e versão | `OS.shell_open` | `ui/` | formulário externo | contato, só se a pessoa quiser |
| Arte e áudio | Originais e arquivos prontos | ver [ASSETS](ASSETS.md) | `art/`, `assets/` | | não |
| CI e exportação | Verificar e gerar os três builds | GitHub Actions | `.github/` | Godot | credenciais em secrets |

Não existem: servidor próprio, API, banco de dados, contas e tarefas agendadas.

### O que vem do Templo Torto
Copiado, sem biblioteca comum: `game/controls.gd`, `game/save/`, `net/session.gd`, `net/eos.gd`, `ui/ui_kit.gd`, tela de opções, `tests/run.sh` e `tests/export.sh`. Conferir na cópia o que era só do templo.

## 3. Diagrama

```mermaid
flowchart LR
  UI[ui/ menu, sala, HUD, resultado] --> G[game/ partida]
  UI --> N[net/ sala e transporte]
  UI -->|abre no navegador| F[Formulário de suporte]
  G --> C[core/ regras puras]
  G --> D[(data/ pistas, veículos e itens)]
  G --> N
  G --> S[(user:// progresso e opções)]
  N -->|teste local| E[ENet]
  N -->|online| O[EOS]
```

Regra de dependência: `core/` não conhece ninguém. Só `net/` conhece ENet e EOS.

## 4. Fluxos principais

### Sozinho (US-05)
A mesma corrida roda com um anfitrião local e sete rivais do computador. Nada de `net/eos.gd` é carregado, então falta de internet, de cadastro ou do addon não impede jogar.

### Pista (US-14 e US-15)
1. A pista é montada como cena na Godot.
2. Um script exporta para `data/` a superfície: altura, piso e muros numa grade, mais os pontos de passagem, as caixas e o traçado dos rivais.
3. `core/` usa só esse arquivo. Pista nova é arquivo novo, sem código novo.
4. A arena de batalha é o mesmo arquivo, com muros fechando um pedaço e sem pontos de passagem.
5. O CI refaz a exportação e falha se cena e dados não combinam.

### Corrida (US-01 a US-04)
A cada passo fixo, `core/` lê os comandos, move os oito veículos, resolve batidas, itens e truques, e atualiza volta e posição. Rivais produzem comandos, como uma pessoa, e passam pela mesma conta.

### Online: quem decide o quê (US-06)

| Dado | Quem calcula | O que trafega |
|---|---|---|
| O próprio veículo | Cada um prevê o seu; quem hospeda corrige | Comandos e estado |
| Veículos dos outros | Quem hospeda; os demais mostram estimativa | Estado, 20 vezes por segundo |
| Sorteio de item, acerto, truque | Quem hospeda | Mensagem confiável |
| Rivais do computador | Quem hospeda, com `core/` | Estado |
| Volta, posição, chegada, pontos | Quem hospeda, em passos da simulação | Mensagem confiável |
| Fumaça, faísca, som | Cada computador | Nada |

Quando uma pessoa cai, quem hospeda troca os comandos dela pelos de um rival. Motivos no [ADR 0002](adr/0002-veiculo-e-rede.md).

### Suporte (US-19)
1. O botão "Fale com a gente" fica no menu e na pausa.
2. Ele abre o formulário no navegador. O endereço leva só o nome do jogo e a versão.
3. O formulário pede tipo (ajuda, erro ou ideia) e mensagem. Contato é opcional, com caixa de consentimento.
4. Se o navegador não abrir, a tela mostra o endereço para copiar.

**Ferramenta: [Tally](https://tally.so).** Vale para os seis jogos, com um formulário só. Conferido em 2026-12-25 nas páginas da empresa:

| Critério | Tally, plano grátis | Google Forms |
|---|---|---|
| Quem responde precisa de conta | Não; resposta enviada sem login em 2026-12-26 | Relatos de pedido de login; anexo exige conta Google |
| Limite de respostas | Sem limite no [uso normal](https://tally.so/help/fair-use-policy) (referência: 50 mil por mês) | não conferido |
| Jogo e versão pelo endereço | [Campo oculto, grátis](https://tally.so/help/hidden-fields) | não conferido |
| Exportar e apagar | [Sim, à mão](https://tally.so/help/gdpr); apagar sozinho por prazo só no plano pago | não conferido |
| Onde ficam os dados | Europa, criptografados | não conferido |

**Endereço:** `https://tally.so/r/OQ0x98?game=scrap-gp&version=<versão>`. Os campos ocultos são `game` (sempre `scrap-gp`) e `version` (a versão do jogo, por exemplo `0.1.0`).

O formulário está na conta do Lucas. O endereço fica em um único lugar do código, para trocar de ferramenta sem mexer no resto.

## 5. Dados

| Dado | Onde | Observação |
|---|---|---|
| Partida em andamento | Memória de quem hospeda | Some ao fim |
| Progresso | `user://garagem.json` | Número de versão; história, melhor posição por taça e dificuldade, tempos e fantasmas |
| Opções | `user://options.cfg` | Valor inválido volta ao padrão |
| Salas | EOS | Somem quando esvaziam |
| Mensagens de suporte | Ferramenta do formulário | Fora do jogo |

- **Gravação segura:** arquivo temporário, cópia `.bak`, troca. Se o principal não abrir, usa a cópia.
- **Versão:** mudança de formato leva função de conversão e teste com arquivo antigo.

## 6. Segurança e privacidade
- **Autenticação:** sem cadastro. A EOS usa um identificador anônimo do aparelho, só no modo online.
- **Mensagem da rede não é confiável:** quem hospeda valida remetente, tipo, tamanho e limites. Nenhum objeto da Godot é lido da rede.
- **Segredos:** nomes em `.env.example`, valores fora do git. O que vai dentro do jogo pode ser extraído, então a política do cliente na EOS recebe só o necessário para salas. Este jogo tem cadastro próprio na Epic, feito pelo Lucas.
- **LGPD, no suporte:** contato opcional, usado só para responder; aviso de privacidade no formulário; apagar a pedido e, à mão, depois de 12 meses. Não pedir idade, documento, nome completo nem anexo.
- **LGPD, no online:** a página do jogo informa que o IP e o identificador do aparelho passam pela Epic e que, em conexão direta, participantes da sala podem descobrir o IP uns dos outros.
- **Addons:** versão fixa e leitura antes de instalar.

## 7. Ambientes e deploy
- **Ambientes:** local com ENet, teste com EOS, lançamento. Não há servidor web nem porta local fixa.
- **Distribuição:** grátis por enquanto; a loja é definida na issue `loja`. Voltar atrás é publicar de novo a versão anterior.
- **Mac e Windows:** sem assinatura paga, o sistema avisa ao abrir. As instruções ficam na página.

## 8. Qualidade e operação
- **Testes:** [TESTING.md](TESTING.md).
- **Diagnóstico:** log local, sem envio automático, sem código de sala nem IP.
- **Metas:** 60 quadros por segundo no Mac M4 Pro e no Nitro; jogável com 100 ms de atraso; build de até 300 MB.

## 9. Riscos

| Risco | Impacto | Resposta |
|---|---|---|
| Batida entre veículos rápidos com atraso | Corrida parece injusta | Medir a 100 ms, com oito, antes de fazer pista; plano B no ADR 0002 |
| Direção sem graça | Nada mais salva o jogo | Primeira pergunta do playtest, sem item |
| Lembrar demais Mario Kart | Problema de marca e de identidade | Itens, sons e nomes próprios; revisão da loja |
| Um veículo vencer sempre | Os outros três somem online | Teste de equilíbrio com margem; conferir com tempos reais |
| Rival do computador travar na pista | Corrida não termina | Teste corre cada pista com sete rivais, nas três dificuldades |
| Cinco modos no primeiro dia | Prazo longo | Rio completo com corrida e relógio antes de taça, batalha e história |
| Pixel tremer em perspectiva | Imagem cansa a vista | Teste de arte na velocidade máxima; opção de resolução maior |
| Serviço da Epic mudar ou cair | Online para | Solo não depende dele; `net/` isolado |

## 10. Decisões (ADR)

| ADR | Decisão | Status |
|---|---|---|
| [0001](adr/0001-stack.md) | Godot 4.7.2 e as ferramentas do Templo Torto | aceita |
| [0002](adr/0002-veiculo-e-rede.md) | Veículo em conta própria sobre superfície exportada, decidido por quem hospeda | aceita |
