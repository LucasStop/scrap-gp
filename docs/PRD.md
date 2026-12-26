# PRD: Sucata GP (Scrap GP)

Jogo de corrida com itens e derrapagem, em veículos feitos de sucata, com 8 corredores e até 4 amigos online. Regras completas no [GDD](GDD.md).

Status: aprovado em 2026-12-25 (Lucas).

## Problem Statement
Quem joga no computador tem poucas corridas de item boas para abrir com três amigos. As que existem ou dependem de personagem famoso, ou capricham no visual e esquecem a direção. E o Brasil quase só aparece como uma pista genérica de praia.

## Solution
Corridas de 2 a 3 minutos com oito sucatas na pista, até quatro delas de amigos, cada veículo com um truque próprio. Quatro estados do Brasil, cinco modos e uma história de rivais que vai do ferro-velho à Taça Brasil. A direção vem primeiro; itens e piada, depois.

## User Stories
Cada história tem critério de aceite, que vira teste ([TESTING.md](TESTING.md), Rastreabilidade). História com tela aparece em [../design/telas.md](../design/telas.md).

Marcos: "P" é o protótipo cinza; "V", o Rio de Janeiro completo, com arte; "L", o lançamento; "D", depois dele. Os critérios com números são proposta, como no GDD.

| ID | Marco | História | Critério de aceite (dado / quando / então) |
|---|---|---|---|
| US-01 | P | Como jogador, quero acelerar, virar e derrapar para ganhar nitro, para sentir que dirijo bem | Dado um veículo na pista, quando derrapo por 1 ou 2 segundos e solto, então ganho o empurrão do nível certo; fora da pista fico mais lento; se caio, volto em 2 segundos |
| US-02 | P | Como jogador, quero ver minha volta e posição corretas, para saber quanto falta | Dado oito corredores, quando passam pelos pontos na ordem, então volta e posição ficam certas; cortar caminho fora do atalho ou andar ao contrário não conta volta |
| US-03 | P | Como jogador, quero pegar e usar itens, para virar a corrida | Dado uma caixa, quando pego, então a chance segue a tabela do GDD para a minha posição; ser atingido custa até 1,5 segundo e dá 2 segundos de proteção; o alvo é avisado antes |
| US-04 | P | Como jogador, quero correr contra rivais do computador, para sempre ter oito na pista | Dado de 1 a 4 pessoas, quando a corrida começa, então o computador completa oito; rivais seguem as mesmas regras, não aceleram por estar atrás e todos terminam nas três dificuldades |
| US-05 | P | Como jogador, quero correr sem internet, para jogar em qualquer lugar | Dado um computador sem internet, sem addon da Epic e sem credencial, quando abro uma corrida, então corro contra sete rivais até o fim |
| US-06 | P | Como jogador, quero entrar na corrida de um amigo com um código, para disputar de casas diferentes | Dado dois computadores em redes diferentes, quando um cria a sala e o outro digita o código, então a corrida começa sem mexer no roteador; com 100 ms de atraso, todos veem a mesma ordem de chegada; quando um convidado cai, então o computador assume o veículo; quando quem hospeda sai, então todos veem o aviso em até 10 segundos |
| US-07 | V | Como jogador, quero veículos que dirigem de jeitos diferentes, para achar o meu | Dado os quatro veículos, quando comparados pelo cálculo do GDD, então a soma das quatro pistas difere em menos de 1% e nenhuma pista em mais de 5%; cada truque faz o que o GDD diz e recarrega em 20 segundos |
| US-08 | V | Como jogador, quero escolher uma criatura e uma cor, para me reconhecer na pista | Dado qualquer piloto e veículo, quando combino, então só a aparência muda; os oito na pista se distinguem por cor e número, também em imagem cinza |
| US-09 | V | Como jogador, quero fácil, médio e difícil, para ajustar o desafio | Dado a escolha antes da corrida, quando mudo a dificuldade, então mudam só o ritmo e o uso de item dos rivais e a posição exigida na história |
| US-10 | V | Como jogador, quero escolher pista, piloto e veículo e correr, para jogar logo | Dado o menu, quando escolho corrida avulsa, então toda pista, piloto e veículo instalado já está aberto, sozinho ou em grupo |
| US-11 | V | Como jogador, quero correr contra meu melhor tempo, para melhorar | Dado uma pista já corrida, quando corro de novo, então vejo o fantasma do melhor tempo, sem itens, e o tempo só é trocado se for menor |
| US-12 | V | Como jogador, quero que história, taças e tempos fiquem guardados, para continuar depois | Dado uma corrida concluída, quando o jogo fecha no meio da gravação ou abre um arquivo de versão antiga, então o progresso anterior continua legível; arquivo de versão mais nova não é sobrescrito |
| US-13 | V | Como jogador, quero ajustar som, controles, texto e movimento, para jogar com conforto | Dado as opções, quando mudo algo e reabro o jogo, então a escolha continua valendo; tudo funciona só com teclado ou só com controle; acelerar automático e reduzir movimento funcionam em todos os modos |
| US-14 | V | Como jogador, quero correr entre a praia e o morro, para começar por um lugar que reconheço | Dado o Rio no médio, quando corro três voltas, então a corrida leva de 2 a 3 minutos e o atalho é mais rápido só quando acerto |
| US-15 | L | Como jogador, quero correr em mais três estados, para cada corrida ser diferente | Dado cada pista no médio, quando corro três voltas, então a corrida leva de 2 a 3 minutos, sem lugar onde alguém fique preso; no Amazonas a água muda o caminho a cada volta; no Paraná o salto pode ser feito por todos os veículos |
| US-16 | L | Como jogador, quero somar pontos em quatro corridas, para disputar um título | Dado quatro corridas seguidas, quando a última termina, então vence quem somou mais pela tabela do GDD, com desempate pela última corrida; se quem hospeda sai, então o aviso mostra os pontos até ali |
| US-17 | L | Como jogador, quero disputar numa arena com itens, para brigar sem dar voltas | Dado uma arena em pedaço fechado de pista, quando os três minutos acabam, então vence quem tem mais acertos; ninguém sai da arena nem fica preso; funciona sozinho e online |
| US-18 | L | Como jogador, quero sair do ferro-velho e vencer a etapa do Brasil, para ter um motivo para correr | Dado cada capítulo, quando venço o duelo e chego na posição pedida, então o próximo abre, com cena de até 20 segundos, com texto; se perco, tento de novo; em grupo, vale a melhor posição; a cena pula na hora sozinho e, em grupo, quando todos aceitam |
| US-19 | L | Como quem joga, comprou ou instalou, quero pedir ajuda, avisar de erro ou mandar ideia, para o jogo melhorar | Dado o menu ou a pausa, quando escolho Fale com a gente, então o formulário abre no navegador com jogo e versão, e nada mais, no endereço; o contato é opcional e pede consentimento; sem navegador, a tela mostra o endereço para copiar |
| US-20 | L | Como jogador de Mac, Windows ou Linux, quero baixar e abrir sem ajuda, para jogar com qualquer amigo | Dado um computador limpo de cada sistema, quando sigo as instruções da página, então o jogo abre e entra na mesma sala que os outros dois |
| US-21 | D | Como jogador de fora do Brasil, quero jogar em inglês, para entender a história | Dado a opção de idioma, quando escolho inglês, então todo o texto aparece em inglês, com o nome e o logo Scrap GP |
| US-22 | D | Como jogador, quero correr em outros estados, para completar o Brasil | Dado a atualização instalada, quando abro o jogo, então há pistas novas, e história, taças e tempos antigos continuam iguais |
| US-23 | D | Como jogador, quero arenas feitas só para batalha, para a briga ter lugares novos | Dado a atualização instalada, quando escolho batalha, então as arenas novas aparecem ao lado das antigas |

## Implementation Decisions
- Godot 4.7.2 com GDScript tipado, com partes copiadas do Templo Torto: [ADR 0001](adr/0001-stack.md).
- O veículo é conta própria, em passo fixo, sobre uma superfície exportada da pista: [ADR 0002](adr/0002-veiculo-e-rede.md).
- A rede é provada no protótipo, com oito na pista, antes da primeira pista com arte.
- Sem servidor, banco de dados nem cadastro.
- Suporte pelo mesmo formulário dos seis jogos ([ARCHITECTURE](ARCHITECTURE.md)).

## Design Decisions
- Marca, cores e interface: [../DESIGN.md](../DESIGN.md) e [guia de marca](../design/brand/README.md).
- 3D retrô com textura em pixel e câmera em perspectiva. O `pixel_view.gd` do Templo Torto não serve, porque é para câmera ortográfica.
- Lançamento só em português. Todo texto já nasce em arquivo de tradução.

## Testing Decisions
- Estratégia por parte: [TESTING.md](TESTING.md).
- Os dois testes mais importantes: os veículos ficam equilibrados nas quatro pistas; e a ordem de chegada é a mesma em todos os computadores.
- Se dirigir é gostoso, só gente jogando diz.

## Out of Scope
- Do lançamento: duas pessoas no mesmo computador, outros idiomas, correr com desconhecidos, pintar e enfeitar veículos.
- Proposta: voz, recordes mundiais, criador de pistas, celular e console.

## Medidas de sucesso (proposta)
- **Protótipo:** o agente testa no Mac e no Nitro, sozinho e com as duas máquinas na mesma sala, e tudo funciona. Quando o Lucas joga, o sinal bom é: ele quer outra corrida já na versão sem item. Se não, a direção muda antes da arte. O teste com três pessoas foi adiado em 2026-12-26; o teste do Lucas não trava. A diversão que ninguém testou é um risco aceito.
- **Lançamento:** três pessoas de fora terminam uma taça online, uma em cada sistema, sem ajuda.

## Further Notes
- **Comparação com Mario Kart é inevitável.** Nome, item, som, personagem e formato de pista precisam ser próprios; o guia de marca já proíbe qualquer lembrança.
- **Últimas Férias** é do mesmo estúdio e também usa veículo improvisado. Aqui há motor, volta, item e nitro; lá, não.
- **Plano longo:** uma pista por estado, nos 10 principais países. O lançamento tem quatro; o formato de pista precisa aceitar as próximas sem mudar o código.

### Decisões da revisão
Valem desde a aprovação de 2026-12-25:
1. O quarto veículo é uma geladeira deitada, rápida em reta e ruim de curva.
2. Os pilotos são bola de estopa, lagarto de mangueira, coruja de calota e sapo de pneu, e só a aparência muda.
3. A história tem 4 duelos, 4 corridas e a Taça Brasil, perto de 45 minutos.
4. Pistas, pilotos e veículos já vêm abertos na corrida avulsa.
5. Rival do computador nunca ganha velocidade por estar atrás; só os itens ajudam quem está atrás.
6. O jogo é grátis por enquanto, como os outros cinco.
