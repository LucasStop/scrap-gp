# GDD: Sucata GP (Scrap GP)

Documento de design do jogo: regras, conteúdo e sensação. Histórias e aceite ficam no [PRD](PRD.md); visual no [DESIGN](../DESIGN.md); origem dos arquivos em [ASSETS](ASSETS.md).

Status: aprovado em 2026-12-25 (Lucas).

Como ler: o que não tem marca foi decidido pelo Lucas em 2026-12-25. O que tem **(proposta)** foi sugerido por IA e aceito como ponto de partida nessa aprovação; pode mudar com o protótipo.

## 1. Resumo
- **Em uma frase:** oito criaturas disputam um campeonato mundial em veículos feitos de sofá, banheira e carrinho de supermercado.
- **Gênero, câmera e jogadores:** corrida em voltas, com itens e derrapagem, em 3D retrô com textura em pixel. Oito corredores, com até 4 amigos online e o resto do computador. Câmera atrás do veículo (proposta).
- **Duração:** corrida de 3 voltas, entre 2 e 3 minutos (proposta). A história deve levar perto de 45 minutos (estimativa).
- **Clima:** competição de verdade, do zero até a grande final, com rivais marcantes.
- **Pilares**, em ordem de desempate (proposta):
  1. Dirigir é bom antes de qualquer item. A derrapagem é a habilidade central.
  2. Cada sucata dirige do seu jeito, e nenhuma é a melhor.
  3. A piada está no veículo; a disputa é séria.

### Parentes próximos e o que muda

| Jogo | Em comum | O que muda aqui |
|---|---|---|
| Mario Kart | Voltas, itens, derrapagem | Veículos de sucata com truque próprio, estados do Brasil |
| Garfield Kart 2 | Corrida com itens no computador | Sem personagem licenciado; o cuidado vai para a direção |
| Parking Garage Rally Circuit | Visual retrô, derrapagem | Oito na pista, itens, história |
| Últimas Férias, do mesmo estúdio | Veículo improvisado | Aqui há motor, volta, item e nitro |

Nada de casco, casca de fruta, cogumelo, estrela ou balão de batalha: item, som e nome são próprios.

## 2. Ciclo de jogo
- **A cada segundo:** acelerar, escolher a linha, derrapar, usar item ou truque.
- **A cada corrida:** largar, ganhar posição, sobreviver à última volta.
- **Entre corridas:** pontos, cena curta, próximo rival.

## 3. Regras

### Dirigir (proposta)
1. Acelerar, frear e virar. Segurar a derrapagem numa curva enche o nitro; soltar usa.
2. O nitro tem dois níveis: 1 segundo derrapando dá empurrão de 0,6 s; 2 segundos, de 1,2 s.
3. Largada: acelerar no momento certo dá um empurrão. Cedo demais, o motor engasga por 1 segundo.
4. Fora da pista é mais lento. Cair volta ao último ponto da pista em 2 segundos.
5. Andar colado atrás de alguém por 1,5 segundo dá velocidade.

### Batida
O mais pesado empurra o mais leve. Ninguém perde peça nem para por causa de batida entre veículos (proposta).

### Truque de cada veículo
Um botão, com recarga de 20 segundos (proposta). Funciona em corrida, taça e batalha; no relógio, também.

### Itens
1. Ficam em caixas de ferro-velho na pista. Cada corredor leva um por vez (proposta).
2. **Mais fortes para quem está atrás.** Chance em cada caixa, em % (proposta):

| Item (proposta) | O que faz | 1º e 2º | 3º a 5º | 6º a 8º |
|---|---|---|---|---|
| Graxa | Poça no chão, faz escorregar | 40 | 15 |  |
| Tampa de panela | Segura um golpe | 35 | 15 |  |
| Buzina | Empurra quem está perto e derruba o que vem voando | 25 | 10 |  |
| Porca | Tiro reto, para a frente ou para trás |  | 25 | 10 |
| Garrafão de nitro | Empurrão de 2 s |  | 25 | 35 |
| Ímã | Puxa você até quem está logo à frente |  | 10 | 20 |
| Pneu solto | Segue pela pista e acerta o primeiro que achar, até 60 m |  |  | 20 |
| Guincho | Leva você pela pista por 4 s, sem risco |  |  | 15 |

3. Ser atingido custa no máximo 1,5 segundo. Depois disso, 2 segundos sem poder ser atingido de novo (proposta).
4. Nenhum item acerta o líder de qualquer distância (proposta).
5. Quem é alvo recebe aviso em som e imagem antes do golpe (proposta).

### Rivais do computador
1. Usam os mesmos veículos, itens e regras.
2. Não ganham velocidade por estar atrás; quem ajuda a recuperar são os itens (proposta).
3. Cada rival tem um jeito: um bloqueia, um arrisca atalho, um guarda item, um derrapa em tudo (proposta).

### Dificuldade (proposta)

| Muda | Fácil | Médio | Difícil |
|---|---|---|---|
| Ritmo dos rivais, sobre o melhor traçado | 88% | 94% | 99% |
| Rivais usam item | às vezes | quase sempre | na melhor hora |
| Para avançar na história | terminar | até 5º | até 3º |

### Número de pessoas
Sempre 8 na pista. Quem falta é do computador. Se alguém cai da conexão, o computador assume o veículo até o fim (proposta). Quem entra no meio espera a próxima corrida (proposta).

### Casos de borda (proposta)
- **Quem abriu a sala sai:** a corrida acaba sem valer. Pontos da taça até a corrida anterior aparecem no aviso.
- **Chegada:** a ordem sai do passo da simulação e da distância; empate exato vai para quem fez a volta mais rápida.
- **Ninguém fica esperando:** 30 segundos depois que a primeira pessoa chega, quem falta é classificado pela posição em que está.
- **Andar ao contrário:** aviso na tela; a volta só conta passando por todos os pontos na ordem.
- **Pausa sozinho:** o jogo para. **Pausa online:** só abre o menu de quem pausou.

## 4. Números de balanceamento
Todos são proposta e moram em um arquivo de dados.

### Veículos

| Veículo | Velocidade máxima | Arrancada | Curva | Peso | Truque (proposta) |
|---|---|---|---|---|---|
| Carrinho de supermercado | 23,0 m/s | alta | alta | 1 | Pulinho: passa por cima de item no chão e corta quina |
| Banheira | 24,0 m/s | média | média | 3 | Espuma: segura um golpe por 3 s; na água não perde velocidade |
| Sofá com motor | 25,3 m/s | média | média | 5 | Molejo: empurra quem está encostado |
| Geladeira deitada | 26,9 m/s | baixa | baixa | 4 | Congelar: 2 s sem perder velocidade fora da pista ou em curva |

Peso vai de 1 a 5. A velocidade máxima foi calculada para igualar a média das quatro pistas.

### Tempo por corrida
Três voltas, sem contar item, derrapagem, truque e batida.

| Pista | Volta | Carrinho de supermercado | Banheira | Sofá com motor | Geladeira deitada |
|---|---|---|---|---|---|
| Rio de Janeiro | 1190 m | 2:52 | 2:53 | 2:53 | 2:53 |
| Bahia | 1090 m | 2:51 | 2:53 | 2:54 | 2:55 |
| Amazonas | 1150 m | 2:32 | 2:31 | 2:31 | 2:32 |
| Paraná | 1290 m | 2:59 | 2:57 | 2:56 | 2:54 |

Em cada pista um veículo se sai um pouco melhor; na soma das quatro, a diferença é de menos de 1%.

### Taça
Pontos por posição: 10, 8, 6, 5, 4, 3, 2, 1. Quem soma mais nas quatro corridas vence. Empate: quem tem a melhor posição na última.

## 5. Controles (proposta)

| Ação | Teclado | Controle |
|---|---|---|
| Acelerar | W | Gatilho direito |
| Frear, ré | S | Gatilho esquerdo |
| Virar | A e D | Analógico esquerdo |
| Derrapar | Espaço, segurar | A / Cruz, segurar |
| Usar item | E | X / Quadrado |
| Truque | Q | B / Círculo |
| Olhar para trás | R | Y / Triângulo |
| Pausar | Esc | Start |

Toda tecla pode ser trocada. Não há voz no jogo.

## 6. Elenco

### Pilotos
Quatro criaturas inventadas. Combinam com qualquer veículo, e só a aparência muda (proposta). Na pista de 8, os pilotos se repetem com cores diferentes.
- **Bola de estopa (proposta):** peluda, vaidosa, acena para a plateia. Arrisca atalho.
- **Lagarto de mangueira (proposta):** comprido, calmo, reclama do trânsito. Bloqueia.
- **Coruja de calota (proposta):** olhos enormes, sabe todas as regras. Guarda item.
- **Sapo de pneu (proposta):** barulhento, ri quando perde. Derrapa em tudo.

### Veículos
Carrinho de supermercado, sofá com motor, banheira e geladeira deitada (a geladeira é proposta).

## 7. História
A volta ao mundo: um campeonato que cruza os países, com a primeira etapa no Brasil. Quem joga sai de um ferro-velho com um veículo montado na véspera.

| Capítulo (proposta) | Duelo contra | Corrida |
|---|---|---|
| 1. Rio de Janeiro | sapo de pneu | 8 na pista |
| 2. Bahia | bola de estopa | 8 na pista |
| 3. Amazonas | lagarto de mangueira | 8 na pista |
| 4. Paraná | campeão do ferro-velho | 8 na pista |
| 5. Taça Brasil | | as 4 pistas, somando pontos |

Quem joga com a criatura do rival enfrenta a coruja de calota no lugar dela.

- **Duelo:** quem joga contra um rival, sem os outros seis (proposta). O quarto rival é o campeão do ferro-velho, uma das criaturas pintada de preto e dourado, sem modelo novo (proposta).
- **Perdeu:** tenta de novo, sem castigo.
- **Em grupo:** vale a melhor posição do grupo, e no duelo basta uma pessoa vencer o rival (proposta).
- **Final do lançamento (proposta):** com a Taça Brasil na mão, chega um convite num idioma que ninguém lê. A próxima etapa é em outro país.
- Cenas de até 20 segundos, com texto, como figurinhas coladas num álbum. Podem ser puladas quando todos concordam (proposta).

## 8. Conteúdo do lançamento

### Pistas

| Pista | Cenário | Marca própria (proposta) |
|---|---|---|
| Rio de Janeiro | praia e morro | Sobe por vielas e desce de uma vez até a orla |
| Bahia | centro histórico | Ladeiras de pedra e curvas fechadas entre casarões coloridos |
| Amazonas | floresta e rio | A água sobe a cada volta e muda o caminho mais rápido |
| Paraná | cataratas | Grande salto por cima da queda-d'água, com névoa |

Cada pista tem um atalho arriscado (proposta).

### Modos
- **História**, **taça** (4 corridas somando pontos), **corrida avulsa**.
- **Contra o relógio**, com fantasma do melhor tempo e sem itens (o "sem itens" é proposta).
- **Batalha:** arena com itens, em um pedaço fechado de cada pista. Três minutos, um ponto por acerto, vence quem tem mais (proposta). Quem é atingido três vezes volta em outro lugar (proposta).

Sozinho, tudo funciona contra o computador. Online, tudo menos o relógio (proposta).

### Depois do lançamento
Os outros estados do Brasil, depois outros países; arenas próprias de batalha.

## 9. Som e música (proposta)
- Cada veículo tem motor próprio: rodinha, estofado rangendo, água chacoalhando, compressor.
- Uma música por pista, original e com ritmo da região; acelera na última volta.
- Derrapagem muda de tom a cada nível do nitro.
- Toda ação importante responde em som e imagem, sem mudar o estado do jogo.

## 10. Progressão
- Todas as pistas, pilotos e veículos já abertos na corrida avulsa, para jogar com amigos no primeiro dia (proposta).
- A história avança por corrida e fica salva.
- Guarda (proposta): história, melhor posição por taça e dificuldade, tempos e fantasmas.

## 11. Acessibilidade (proposta)
- Teclas e botões configuráveis; acelerar automático; derrapar em segurar ou alternar.
- Reduzir movimento: sem tremor, sem linhas de velocidade, câmera mais distante.
- Item e alerta têm forma e som próprios, nunca só cor. Cada corredor tem número.
- Tamanho do texto e legendas para sons importantes.

## 12. Fora do primeiro lançamento
Duas pessoas no mesmo computador, outros idiomas, correr com desconhecidos, pintar e enfeitar veículos. Também ficam fora (proposta): voz, recordes mundiais, criador de pistas, celular e console.

## 13. Perguntas do protótipo e do playtest
1. Dirigir é gostoso sem nenhum item?
2. A pessoa aprende a derrapar sem ler instrução?
3. Quem fica em último ainda acredita que dá?
4. Quem vence sente que mereceu?
5. Online, a batida parece justa para os dois?
6. Pedem mais uma corrida?
