# Backlog: Sucata GP

Fonte das issues iniciais. `~/.claude/templates/criar-issues.sh` lê este arquivo e cria uma issue por bloco `## `. Depois de criadas, a issue no GitHub é a fonte e este arquivo vira histórico.

Formato do bloco: `## título`, linhas de metadado (`id:`, `labels:`, `pai:` vira sub-issue, `depende:` vira "bloqueada por") e corpo em Markdown.

Status: Aprovado em 2026-12-25 (Lucas).

## epic: Fundação
id: fundacao
labels: epic

Base do projeto antes do protótipo: esteira, contas externas e projeto vazio.

## epic: MVP
id: mvp
labels: epic
depende: fundacao

Protótipo cinza, Rio de Janeiro completo com arte e lançamento das 4 pistas com os 5 modos.

## epic: Depois do lançamento
id: depois
labels: epic
depende: mvp

Versão em inglês, próximos estados e arenas próprias. Novas histórias entram aqui.

## chore(ci): esteira de CI e lefthook rodando
id: ci
labels: fundacao
pai: fundacao

Rodar cada passo do CI localmente, `lefthook install`, ligar o CI no GitHub e marcar como obrigatório.

Aceite: PR de teste passa no CI; commit com segredo é barrado pelo hook.

## chore(net): cadastro do jogo na Epic
id: epic-cadastro
labels: fundacao
pai: fundacao

O Lucas cria o produto na Epic e guarda as credenciais fora do git. O repositório recebe só os nomes das variáveis.

Aceite: `.env.example` com os nomes; sala criada em teste local.

## chore(suporte): ligar o jogo ao formulário comum
id: formulario
labels: fundacao
pai: fundacao

O formulário é o mesmo dos seis jogos, criado na issue de suporte do Palco Abaixo. Aqui entra só o nome do jogo e o endereço.

Aceite: resposta de teste chega com Sucata GP e a versão.

## chore(build): projeto vazio exportado para os três sistemas
id: esqueleto
labels: prototipo
pai: mvp
depende: ci

Criar `project.godot`, pastas, gdUnit4 e `export_presets.cfg`, copiando do Templo Torto o que a arquitetura lista. Conferir de novo as versões do ADR 0001 antes de instalar.

Aceite: os três arquivos saem do CI e abrem em máquina real.

## feat(net): oito veículos com atraso simulado no mesmo Mac
id: rede-local
labels: prototipo
pai: mvp
depende: us-03, us-04

Quatro instâncias e quatro rivais do computador, a 100 ms, com batida e item, conforme o ADR 0002.

Aceite: os critérios do ADR 0002 cumpridos em cinco corridas seguidas; resultado registrado nele.

## test(playtest): protótipo cinza com gente jogando
id: playtest
labels: prototipo
pai: mvp
depende: us-05, us-06

Roteiro com as perguntas da seção 13 do GDD, primeiro sem item, depois com item, sozinho e online.

Aceite: respostas registradas e decisão do Lucas: seguir, mudar ou parar.

## docs(design): prototipar e aprovar as telas
id: telas
labels: fatia-vertical, design
pai: mvp
depende: playtest

Um protótipo por tela de `design/telas.md`, com os tokens do `DESIGN.md`.

Aceite: toda tela do lançamento com protótipo e data de aprovação.

## feat(ui): menu, escolha, sala, HUD, resultado e pausa
id: interface
labels: fatia-vertical, design
pai: mvp
depende: telas, us-06, us-07, us-08, us-09

Telas T01 a T06, T09 e T11 no lugar dos textos e atalhos do protótipo. As outras telas ficam nas próprias histórias.

Aceite: cada tela igual ao protótipo aprovado, usável só com teclado ou só com controle; sala criada e acessada por código sem linha de comando.

## docs(assets): teste de arte de um trecho do Rio
id: arte
labels: fatia-vertical, design
pai: mvp
depende: playtest

Um piloto, um veículo e 200 metros de pista na Godot, em perspectiva e na velocidade máxima.

Aceite: vídeo curto e capturas em três tamanhos de janela aprovados pelo Lucas, sem tremor que canse a vista.

## feat(audio): som e música do lançamento
id: audio
labels: lancamento
pai: mvp
depende: us-15

Motor por veículo, derrapagem, itens, avisos e uma música por pista, com origem em `docs/ASSETS.md`.

Aceite: toda ação importante tem som e equivalente visual.

## US-01: dirigir e derrapar
id: us-01
labels: feature, prototipo
pai: mvp
depende: esqueleto

Como jogador, quero acelerar, virar e derrapar para ganhar nitro, para sentir que dirijo bem.

Aceite: Dado um veículo na pista, quando derrapo por 1 ou 2 segundos e solto, então ganho o empurrão do nível certo; fora da pista fico mais lento; se caio, volto em 2 segundos.

## US-02: voltas e posição
id: us-02
labels: feature, prototipo
pai: mvp
depende: us-01

Como jogador, quero ver minha volta e posição corretas, para saber quanto falta.

No protótipo, volta e posição aparecem em texto simples. A tela vem na issue `interface`.

Aceite: Dado oito corredores, quando passam pelos pontos na ordem, então volta e posição ficam certas; cortar caminho fora do atalho ou andar ao contrário não conta volta.

## US-03: itens
id: us-03
labels: feature, prototipo
pai: mvp
depende: us-02

Como jogador, quero pegar e usar itens, para virar a corrida.

Aceite: Dado uma caixa, quando pego, então a chance segue a tabela do GDD para a minha posição; ser atingido custa até 1,5 segundo e dá 2 segundos de proteção; o alvo é avisado antes.

## US-04: rivais do computador
id: us-04
labels: feature, prototipo
pai: mvp
depende: us-02

Como jogador, quero correr contra rivais do computador, para sempre ter oito na pista.

Aceite: Dado de 1 a 4 pessoas, quando a corrida começa, então o computador completa oito; rivais seguem as mesmas regras, não aceleram por estar atrás e todos terminam nas três dificuldades.

## US-05: jogar sozinho sem internet
id: us-05
labels: feature, prototipo
pai: mvp
depende: us-04

Como jogador, quero correr sem internet, para jogar em qualquer lugar.

No protótipo, a corrida abre direto, sem menu.

Aceite: Dado um computador sem internet, sem addon da Epic e sem credencial, quando abro uma corrida, então corro contra sete rivais até o fim.

## US-06: jogar com amigos pela internet
id: us-06
labels: feature, prototipo
pai: mvp
depende: rede-local, epic-cadastro

Como jogador, quero entrar na corrida de um amigo com um código, para disputar de casas diferentes.

No protótipo, criar e entrar na sala é por argumento de linha de comando, sem tela. A tela da sala vem na issue `interface`.

Aceite: Dado dois computadores em redes diferentes, quando um cria a sala e o outro digita o código, então a corrida começa sem mexer no roteador; com 100 ms de atraso, todos veem a mesma ordem de chegada; quando um convidado cai, então o computador assume o veículo; quando quem hospeda sai, então todos veem o aviso em até 10 segundos.

## US-07: quatro veículos com truque
id: us-07
labels: feature, fatia-vertical
pai: mvp
depende: us-01, us-03

Como jogador, quero veículos que dirigem de jeitos diferentes, para achar o meu.

Aceite: Dado os quatro veículos, quando comparados pelo cálculo do GDD, então a soma das quatro pistas difere em menos de 1% e nenhuma pista em mais de 5%; cada truque faz o que o GDD diz e recarrega em 20 segundos.

## US-08: quatro pilotos
id: us-08
labels: feature, fatia-vertical
pai: mvp
depende: telas

Como jogador, quero escolher uma criatura e uma cor, para me reconhecer na pista.

Aceite: Dado qualquer piloto e veículo, quando combino, então só a aparência muda; os oito na pista se distinguem por cor e número, também em imagem cinza.

## US-09: três dificuldades
id: us-09
labels: feature, fatia-vertical
pai: mvp
depende: us-04

Como jogador, quero fácil, médio e difícil, para ajustar o desafio.

Aceite: Dado a escolha antes da corrida, quando mudo a dificuldade, então mudam só o ritmo e o uso de item dos rivais e a posição exigida na história.

## US-10: corrida avulsa
id: us-10
labels: feature, fatia-vertical
pai: mvp
depende: us-07, us-08, us-09, interface

Como jogador, quero escolher pista, piloto e veículo e correr, para jogar logo.

Aceite: Dado o menu, quando escolho corrida avulsa, então toda pista, piloto e veículo instalado já está aberto, sozinho ou em grupo.

## US-11: contra o relógio
id: us-11
labels: feature, fatia-vertical
pai: mvp
depende: us-02

Como jogador, quero correr contra meu melhor tempo, para melhorar.

Aceite: Dado uma pista já corrida, quando corro de novo, então vejo o fantasma do melhor tempo, sem itens, e o tempo só é trocado se for menor.

## US-12: progresso guardado
id: us-12
labels: feature, fatia-vertical
pai: mvp
depende: us-11

Como jogador, quero que história, taças e tempos fiquem guardados, para continuar depois.

Aceite: Dado uma corrida concluída, quando o jogo fecha no meio da gravação ou abre um arquivo de versão antiga, então o progresso anterior continua legível; arquivo de versão mais nova não é sobrescrito.

## US-13: opções e acessibilidade
id: us-13
labels: feature, fatia-vertical
pai: mvp
depende: telas

Como jogador, quero ajustar som, controles, texto e movimento, para jogar com conforto.

Aceite: Dado as opções, quando mudo algo e reabro o jogo, então a escolha continua valendo; tudo funciona só com teclado ou só com controle; acelerar automático e reduzir movimento funcionam em todos os modos.

## US-14: pista do Rio de Janeiro
id: us-14
labels: feature, fatia-vertical
pai: mvp
depende: us-04, arte

Como jogador, quero correr entre a praia e o morro, para começar por um lugar que reconheço.

Aceite: Dado o Rio no médio, quando corro três voltas, então a corrida leva de 2 a 3 minutos e o atalho é mais rápido só quando acerto.

## US-15: pistas da Bahia, do Amazonas e do Paraná
id: us-15
labels: feature, lancamento
pai: mvp
depende: us-14

Como jogador, quero correr em mais três estados, para cada corrida ser diferente.

Aceite: Dado cada pista no médio, quando corro três voltas, então a corrida leva de 2 a 3 minutos, sem lugar onde alguém fique preso; no Amazonas a água muda o caminho a cada volta; no Paraná o salto pode ser feito por todos os veículos.

## US-16: taça
id: us-16
labels: feature, lancamento
pai: mvp
depende: us-15

Como jogador, quero somar pontos em quatro corridas, para disputar um título.

Aceite: Dado quatro corridas seguidas, quando a última termina, então vence quem somou mais pela tabela do GDD, com desempate pela última corrida; se quem hospeda sai, então o aviso mostra os pontos até ali.

## US-17: batalha
id: us-17
labels: feature, lancamento
pai: mvp
depende: us-15

Como jogador, quero disputar numa arena com itens, para brigar sem dar voltas.

Aceite: Dado uma arena em pedaço fechado de pista, quando os três minutos acabam, então vence quem tem mais acertos; ninguém sai da arena nem fica preso; funciona sozinho e online.

## US-18: história: Taça Brasil
id: us-18
labels: feature, lancamento
pai: mvp
depende: us-16, telas

Como jogador, quero sair do ferro-velho e vencer a etapa do Brasil, para ter um motivo para correr.

Aceite: Dado cada capítulo, quando venço o duelo e chego na posição pedida, então o próximo abre, com cena de até 20 segundos, com texto; se perco, tento de novo; em grupo, vale a melhor posição; a cena pula na hora sozinho e, em grupo, quando todos aceitam.

## US-19: falar com a gente
id: us-19
labels: feature, lancamento
pai: mvp
depende: telas, formulario

Como quem joga, comprou ou instalou, quero pedir ajuda, avisar de erro ou mandar ideia, para o jogo melhorar.

Aceite: Dado o menu ou a pausa, quando escolho Fale com a gente, então o formulário abre no navegador com jogo e versão, e nada mais, no endereço; o contato é opcional e pede consentimento; sem navegador, a tela mostra o endereço para copiar.

## US-20: baixar e abrir
id: us-20
labels: feature, lancamento
pai: mvp
depende: us-05, us-06, us-10, us-12, us-13, us-17, us-18, us-19, audio, loja

Como jogador de Mac, Windows ou Linux, quero baixar e abrir sem ajuda, para jogar com qualquer amigo.

Aceite: Dado um computador limpo de cada sistema, quando sigo as instruções da página, então o jogo abre e entra na mesma sala que os outros dois.

## US-21: versão em inglês
id: us-21
labels: feature, depois-do-lancamento
pai: depois
depende: us-20

Como jogador de fora do Brasil, quero jogar em inglês, para entender a história.

Aceite: Dado a opção de idioma, quando escolho inglês, então todo o texto aparece em inglês, com o nome e o logo Scrap GP.

## US-22: próximos estados
id: us-22
labels: feature, depois-do-lancamento
pai: depois
depende: us-20

Como jogador, quero correr em outros estados, para completar o Brasil.

Aceite: Dado a atualização instalada, quando abro o jogo, então há pistas novas, e história, taças e tempos antigos continuam iguais.

## US-23: arenas próprias
id: us-23
labels: feature, depois-do-lancamento
pai: depois
depende: us-20

Como jogador, quero arenas feitas só para batalha, para a briga ter lugares novos.

Aceite: Dado a atualização instalada, quando escolho batalha, então as arenas novas aparecem ao lado das antigas.

## docs(loja): página, capa e imagens da loja
id: loja
labels: lancamento, design
pai: mvp
depende: us-16, us-17, arte

Capa com o logo sobre arte do jogo, imagem com os quatro veículos na pista, texto da página, instruções para abrir, aviso de privacidade e declaração de uso de IA.

Aceite: página completa em rascunho, sem nada que lembre marca de outra empresa, aprovada pelo Lucas antes de publicar.

Mídia e divulgação (GIFs, banner, trailer, miniatura, devlog e conferência) seguem `docs/PUBLISH.md` da pasta `draft-take` do estúdio, fora deste repositório.
