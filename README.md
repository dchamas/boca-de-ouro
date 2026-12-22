# Boca de Ouro

```text
██████╗  ██████╗  ██████╗ █████╗     ██████╗ ███████╗     ██████╗ ██╗   ██╗██████╗  ██████╗
██╔══██╗██╔═══██╗██╔════╝██╔══██╗    ██╔══██╗██╔════╝    ██╔═══██╗██║   ██║██╔══██╗██╔═══██╗
██████╔╝██║   ██║██║     ███████║    ██║  ██║█████╗      ██║   ██║██║   ██║██████╔╝██║   ██║
██╔══██╗██║   ██║██║     ██╔══██║    ██║  ██║██╔══╝      ██║   ██║██║   ██║██╔══██╗██║   ██║
██████╔╝╚██████╔╝╚██████╗██║  ██║    ██████╔╝███████╗    ╚██████╔╝╚██████╔╝██║  ██║╚██████╔╝
╚═════╝  ╚═════╝  ╚═════╝╚═╝  ╚═╝    ╚═════╝ ╚══════╝     ╚═════╝  ╚═════╝ ╚═╝  ╚═╝ ╚═════╝


                          texto em português que soa natural
```

O Boca de Ouro reescreve texto em português com marcas de IA para que soe natural, sem alterar o conteúdo. Quando você pede, também escreve com gíria brasileira. Ele parte do guia [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), que os editores da Wikipédia usam para pegar texto gerado, e foi calibrado com 215 mil palavras de prosa brasileira editada. Funciona no Claude Code, no Codex, no Cursor e em qualquer agente que aceite skills.

**Antes:**
> É com imensa alegria que anunciamos que os rascunhos compartilhados finalmente chegaram! 🚀 Por meses, nossa própria equipe se afogava em arquivos chamados final_v7.docx — e sabíamos que tinha que existir um jeito melhor. Agora duas pessoas podem editar o mesmo documento ao mesmo tempo, com cada mudança aparecendo ao vivo para as duas. Não é só uma funcionalidade; é uma nova forma de colaborar. Além disso, os comentários ficam ancorados na frase exata a que se referem, mesmo quando o texto em volta evolui. E o melhor? Está disponível hoje em todos os planos, totalmente grátis. Pense nisso.

**Depois:**
> Os rascunhos compartilhados saíram hoje. Durante meses a nossa equipe passou de mão em mão arquivos chamados final_v7.docx, então criamos um jeito de duas pessoas editarem o mesmo documento ao mesmo tempo, com a mudança de uma aparecendo ao vivo para a outra. Os comentários ficam presos à frase de que falam, mesmo quando o texto em volta muda. É grátis em todos os planos.

**Depois, no Modo Boca Solta (dose coloquial):**
> Saiu o rascunho compartilhado, pessoal. A gente passou meses jogando final_v7.docx de um lado pro outro, até que deu ranço e resolvemos: agora duas pessoas editam o mesmo documento ao mesmo tempo, e o que uma muda aparece na hora pra outra. O comentário fica grudado na frase dele, mesmo se o texto em volta mudar. E é na faixa, em todos os planos.

O Boca de Ouro edita para quem lê. Enganar detector de IA não é o objetivo, e os detectores continuam marcando boa parte do que ele produz.

```text
                              .-~~~-.  .-~~~-.
                            .'       \/       '.
 - - - - - - - - - - - -   (  |__|__|$$|__|__|  )   - - - - - - - - - - - -
                            '.                .'
                              '-.__________.-'
```

## O que tem de brasileiro aqui

Traduzir um guia feito para o inglês não resolve, porque os vícios de IA em português são outros. O Boca de Ouro cobre os que são próprios da língua:

- **Conectivos de redação do Enem:** "Além disso", "Nesse sentido", "Dessa forma", "Em suma", "Vale ressaltar".
- **Tradutês:** "no final do dia", "é sobre", "endereçar um problema", "uma poderosa ferramenta". Português pensado em inglês.
- **Papo de coach e LinkedInês:** "gratidão", "jornada", "sair da zona de conforto", "entregar valor".
- **Burocratês e gerundismo:** "Prezados colaboradores", "vamos estar realizando a implementação".
- **Fugir de é, tem e faz:** "possui", "conta com", "atua como", "realizar".
- **Frases de régua:** tudo do mesmo tamanho, palavra comprida onde cabia uma curta.
- **Pontuação importada:** travessão colado, aspas simples, `2,300,000`, `05/07/2025`.

Ao todo são [30 padrões](#os-30-padrões), numerados do mais forte ao mais fraco.

```text
      ) )                                .------------.
     ( (            .-~~~-.  .-~~~-.    (  opa, bora?  )       .-o--o-.
    .-----.       .'  |__|$$|__|__|  '.  '-.----------'       o  .--.  o
    |~~~~~|]     (                    )  /                    | (    ) |
    '-----'       '.    .------.    .'                        o  '--'  o
   '-------'        '-.__________.-'                           '-o--o-'
```

## Modos e como ativar

O Boca de Ouro tem dois modos. O **padrão** tira as marcas de IA e não põe gíria nenhuma. O **Boca Solta** reescreve com gíria, em três doses. Você escolhe na primeira linha do pedido, e o texto vem embaixo.

| Você quer | Escreva na primeira linha | O que sai |
|-----------|---------------------------|-----------|
| Só tirar as marcas de IA | `/boca-de-ouro` | Texto limpo, sem gíria |
| Um toque de gíria | `/boca-de-ouro boca solta leve` | Texto normal com uma gíria nacional a cada três ou quatro frases |
| Tom de conversa | `/boca-de-ouro boca solta` | Fala escrita ("pra", "tá", "a gente") com uma gíria por frase |
| A voz de uma região | `/boca-de-ouro boca solta regional, mineiro` | O jeito de falar de um lugar, carregado |

Três detalhes:

- "Boca solta" sem dose vale como **coloquial**, a dose do meio.
- A dose **regional** precisa de uma região: carioca, paulista, mineiro, nordestino, gaúcho ou nortista. Se você não disser, a skill pergunta.
- Sem "boca solta" no pedido, a skill nunca põe gíria no texto.

Sem a barra também funciona: "reescreve com gíria, dose leve" ou "passa pro jeito gaúcho de falar" ativam o mesmo modo.

### O mesmo texto em cada dose

**Entrada:**
> A entrega atrasou dois dias porque o caminhão quebrou na estrada. O pedido chega na sexta-feira e o frete será devolvido.

**`boca solta leve`**
> Deu ruim na entrega: o caminhão quebrou na estrada e atrasamos dois dias. O pedido chega na sexta-feira e o frete será devolvido.

**`boca solta`** (coloquial)
> Deu ruim na entrega: o caminhão quebrou na estrada e a gente atrasou dois dias. Seu pedido chega na sexta, e o frete a gente devolve, fechou?

**`boca solta regional, mineiro`**
> Ô trem custoso: o caminhão quebrou na estrada e a entrega atrasou dois dias. Mas ó, na sexta o pedido tá aí, e o frete a gente devolve, uai.

### De onde vem a gíria

O repertório fica em [`references/girias.md`](references/girias.md): mais de 350 entradas entre gíria nacional, de internet e geração Z, regional (Rio, São Paulo, Minas, Nordeste, Sul, Norte), de futebol, de bar e de trabalho, expressões idiomáticas e palavras saborosas como borogodó, ziriguidum, fuzuê e escafeder-se. Cada entrada traz sentido e validade (corrente, jovem, datada, regional), e há uma lista de palavras para usar com cuidado ou não usar.

As regras valem para as três doses: uma região por vez, gíria tem idade, fato e número ficam inteiros, nada de caricatura ("naum"), nada que rebaixe grupo de gente, e nada de gíria em contrato, bula, demissão ou luto.

```text
 _________________________________________________________________________
  \ B / \ O / \ C / \ A / \ * / \ D / \ E / \ * / \ O / \ U / \ R / \ O /
   \ /   \ /   \ /   \ /   \ /   \ /   \ /   \ /   \ /   \ /   \ /   \ /
    v     v     v     v     v     v     v     v     v     v     v     v
```

## Instalação

Depois de instalada, a skill responde a `/boca-de-ouro`.

### Claude Code

```text
/plugin marketplace add dchamas/boca-de-ouro
/plugin install boca-de-ouro@boca-de-ouro
```

O plugin responde a `/boca-de-ouro:boca-de-ouro`. Pede Claude Code 2.1.142 ou mais novo; em versões anteriores, use `npx skills add dchamas/boca-de-ouro --global --agent claude-code`.

### Codex

```bash
npx skills add dchamas/boca-de-ouro --global --agent codex
```

### Claude.ai e Claude Desktop

Baixe este repositório como ZIP (**Code → Download ZIP**) e envie como skill em Configurações. A pasta `references/` vai junto; o Modo Boca Solta precisa dela.

### Outros agentes

```bash
npx skills add dchamas/boca-de-ouro --global --agent '*'
```

Isso instala o Boca de Ouro em todo agente que a Skills CLI conhece, incluindo Gemini CLI, GitHub Copilot e Windsurf. Tire o `--global` para instalar só no projeto atual. Para um agente que a Skills CLI não conhece, copie o `SKILL.md` e a pasta `references/` para a pasta de skills dele.

## Uso

Chame a skill direto:

```
/boca-de-ouro

[cole o texto aqui]
```

Ou peça em linguagem comum:

```
Tira o sotaque de IA deste texto: [seu texto]
```

Para escrever com gíria, ponha o modo na primeira linha (as opções estão em [Modos e como ativar](#modos-e-como-ativar)):

```
/boca-de-ouro boca solta leve

[cole o texto aqui]
```

Para reescrever um arquivo, dê o caminho:

```
Passa o Boca de Ouro na prosa de docs/post-lancamento.md
```

### Com a sua voz

Se quiser que a reescrita soe mais como você, inclua uma amostra:

```
/boca-de-ouro

Aqui vai uma amostra do meu texto para você copiar a voz:
[cole 2 ou 3 parágrafos seus]

Agora reescreva isto:
[cole o texto gerado]
```

O Boca de Ouro segue o ritmo, o vocabulário, a pontuação e as manias da amostra, inclusive travessões, se você os usa.

### Texto em outra língua

Os padrões valem para qualquer língua; só a lista de palavras vigiadas é do português. Se o texto está em inglês ou espanhol, a skill aplica a mesma lógica com o vocabulário daquela língua.

```text
  _.-'""'-._.-'""'-._.-'""'-._.-'""'-._.-'""'-._.-'""'-._.-'""'-._.-'""'-.
  "'-._.-'""'-._.-'""'-._.-'""'-._.-'""'-._.-'""'-._.-'""'-._.-'""'-._.-'"
  _.-'""'-._.-'""'-._.-'""'-._.-'""'-._.-'""'-._.-'""'-._.-'""'-._.-'""'-.
```

## Como funciona

Um modelo de linguagem escreve o que tem mais chance de vir a seguir, então por padrão faz a escolha que serve ao maior número de leitores e assuntos. Uma pessoa escolhe para um leitor e um assunto. Cada marca que o Boca de Ouro procura é uma forma dessa escolha automática: uma frase que faz cena em vez de dar um fato, ritmo ou formatação aplicados por regra, linguiça enchida, sobra do chat, ou uma resposta que chove no molhado.

A skill localiza cada marca, da mais forte para a mais fraca, rascunha a reescrita sem tratar a estrutura original como fixa, confere o rascunho com os padrões e com as afirmações do original, e depois escreve a versão final. Não inventa nada: nome, número, data, citação e autoria precisam vir do texto ou de quem escreve. Também não fabrica sentimento. Se o original não tem ponto de vista, a reescrita não ganha um "entendemos a sua frustração" para parecer calorosa.

Limpar não é secar. Cada gênero guarda o calor que tem: e-mail entre colegas começa com "Pessoal,", bilhete de escola pode ser simpático, legenda pode levar hashtag. E o ritmo tem meta medida: frase mediana de 16 palavras, com uma curta de vez em quando e uma longa a cada sete, em vez da marcha de frases iguais.

## Benchmark

A versão 1.1.0 foi testada em cinco rodadas cegas: textos de chatbot gerados por um agente que não conhecia a skill, reescritos em condições diferentes e julgados sem identificação por dois avaliadores (uma "editora" e um "leitor desconfiado"). O relato completo, com o que deu errado no caminho, está em [BENCHMARK.md](BENCHMARK.md). O resumo:

| Rodada | Textos | O que mediu | Resultado |
|--------|--------|-------------|-----------|
| 1 | 8 | Rascunho da 1.1.0 contra a 1.0.0 e contra um pedido simples ("reescreva para soar natural") | Rascunho em 1º em 11 de 16 julgamentos |
| 2 | 6 novos | Mesmas condições | Pedido simples em 1º em 9 de 12; rascunho, em nenhum |
| 3 | 6 novos | Rascunho ajustado | Empate técnico entre pedido simples e 1.0.0; rascunho atrás |
| 4 | 12 das rodadas 2 e 3 | Versão final (checagem de regressão, não conta como prova) | Final em 1º em 18 de 24 |
| 5 | 8 novos | Versão final contra o pedido simples | Final preferida em 10 de 16; detalhes inventados: 6 contra 16 |

O que dá para dizer com honestidade: qualquer reescrita ganha de lavada do texto original de chatbot (último lugar em 40 de 40 julgamentos). Entre a skill e um pedido simples a um bom modelo, a diferença é pequena e oscilou de rodada para rodada. A vantagem mais firme da versão final apareceu na fidelidade: ela inventa bem menos detalhe. Os avaliadores são modelos, não gente, e as amostras são pequenas.

```text
                              .-~~~-.  .-~~~-.
                            .'       \/       '.
 - - - - - - - - - - - -   (  |__|__|$$|__|__|  )   - - - - - - - - - - - -
                            '.                .'
                              '-.__________.-'
```

## Os 30 padrões

Os padrões estão numerados por força e frequência. Os seis primeiros justificam edição com uma ocorrência só. Padrões marcados *fraco sozinho* contam só quando várias marcas aparecem no mesmo trecho, porque um escritor cuidadoso pode usar qualquer um deles de propósito.

### A. Fazer cena em vez de dizer

| # | Padrão | Antes | Depois |
|---|--------|-------|--------|
| 1 | **Não é X, é Y** | "Não é só X, é Y", "Isso não quer dizer X. Quer dizer Y." | Diga o ponto direto |
| 2 | **Frase de efeito e fragmentos dramáticos** | "É isso que importa." depois de cada seção; "E o melhor? É grátis."; "Fica o aprendizado." | Corte o fecho que repete ou explica; junte fragmentos numa afirmação específica |
| 3 | **Filosofia de para-choque** | "No fundo, o que realmente importa é...", "Simetria é a linguagem da confiança" | Troque a máxima pela afirmação específica |
| 4 | **Enrolação antes do ponto** | "Em um mundo cada vez mais...", "Vamos mergulhar", "Sinceramente? Depende..." | Comece pelo fato, pela pessoa ou pelo pedido |
| 5 | **Discutir com ninguém** | "Isso não é só sobre...", "Uma abordagem tentadora seria..." | Tire a objeção que ninguém fez; guarde a afirmação real |
| 6 | **Conectivos de redação do Enem** | "Além disso...", "Nesse sentido...", "Dessa forma...", "Vale ressaltar que..." | Corte o conectivo; ligue com "mas", "e", dois-pontos ou ponto final |

### B. Ritmo por regra

| # | Padrão | Antes | Depois |
|---|--------|-------|--------|
| 7 | **Trincas forçadas** | "inovação, inspiração e insights"; três exemplos e uma lição | Use o número de itens que o sentido pede |
| 8 | **Frases começando igual** | "Ela reparou... Ela reparou... Ela guardou..." | Junte as frases ou troque o sujeito |
| 9 | **Frases de régua** | Três frases seguidas do mesmo tamanho; período emendado com "e... e... e" | Alterne: depois de uma frase de trinta palavras, uma de cinco; sem picotar |
| 10 | **Travessão para tudo** | "a política — anunciada sem aviso — afeta" em toda frase; "palavra—palavra" | Vírgula, dois-pontos, parênteses ou ponto; travessão com espaços na taxa da prosa editada |
| 11 | **Em cima do muro** (*fraco sozinho*) | "pode-se potencialmente argumentar que talvez" | Guarde só as ressalvas que a fonte sustenta |
| 12 | **Burocratês e gerundismo** (*fraco sozinho*) | "Prezados colaboradores", "vamos estar realizando a implementação" | "Pessoal," e o verbo: "implantamos" |
| 13 | **Voz passiva e sujeito ausente** (*fraco sozinho*) | "Nenhum arquivo de configuração necessário" | Nomeie quem age quando isso ajuda |

### C. Encher linguiça e pegar autoridade emprestada

| # | Padrão | Antes | Depois |
|---|--------|-------|--------|
| 14 | **Palavras-cacoete de IA** | "mergulhar... testemunho... cenário... evidenciando... robusto" | Palavras comuns |
| 15 | **Importância inflada** | "marcando um momento crucial", "O futuro é promissor" | Guarde o fato e tire a importância; termine no último fato concreto |
| 16 | **Ligação vaga** | "associado à direção de", "em conexão com" | Diga a relação que a fonte dá |
| 17 | **Caudas em gerúndio** | "simbolizando... refletindo... evidenciando..." | Guarde só o que a fonte sustenta |
| 18 | **Papo de folheto** | "aninhada na deslumbrante região", "feito com amor", "garanta já o seu" | Diga o que a coisa é |
| 19 | **Autoridade emprestada** | "Especialistas acreditam...", "citada no NYT, na BBC e no FT" | Nomeie a fonte real e o que ela disse, ou tire |
| 20 | **Fugir de é, tem e faz** | "atua como... possui... conta com... realizar" | "é... tem... faz" |
| 21 | **Tradutês** | "No final do dia, é sobre endereçar os problemas"; "uma poderosa ferramenta" | "No fim das contas, importa resolver o problema" |
| 22 | **Papo de coach e LinkedInês** | "É com muita alegria que compartilho... Gratidão! 🚀 #novosdesafios" | Conte o fato; agradeça com nome e motivo |

### D. Formatação por regra

| # | Padrão | Antes | Depois |
|---|--------|-------|--------|
| 23 | **Negrito como enfeite** | "**OKRs**, **KPIs**"; "**Desempenho:** O desempenho melhorou" | Tire o negrito; transforme lista rotulada em prosa |
| 24 | **Títulos decorativos** | "Negociações Estratégicas E Parcerias", "X: um guia completo", "🚀 Fase de lançamento:" | Só a primeira maiúscula; sem emoji nem seta; diga o que a seção contém |
| 25 | **Pontuação importada do inglês** (*fraco sozinho*) | `'assim'`, `R$ 2,300,000`, `05/07/2025`, `palavra—palavra` | `"assim"`, `2,3 milhões de reais`, `5 de julho de 2025` |

### E. Sobras do chat e do rascunho

| # | Padrão | Antes | Depois |
|---|--------|-------|--------|
| 26 | **Resíduo de chatbot** | "Ótima pergunta! ... Espero ter ajudado!", "Entendemos a sua frustração" | Tire a embalagem e guarde o conteúdo |
| 27 | **Ressalvas de conhecimento e chutes** | "Embora os detalhes sejam limitados nas fontes disponíveis, tudo indica que..." | Diga o que a fonte mostra, ou tire a frase |
| 28 | **Título repetido na primeira frase** | "## Desempenho" + "Velocidade importa." | Tire a frase que repete o título |
| 29 | **Falar do texto em vez do assunto** | "Esta função foi adicionada para substituir...", "A tabela abaixo compara..." | Descreva o assunto, não o documento |

### F. Errar de leitor

| # | Padrão | Antes | Depois |
|---|--------|-------|--------|
| 30 | **Chover no molhado** | Uma resposta que refaz o diagnóstico e prova o plano antes de dizer a decisão | Comece pela decisão; o resto vai para o ticket |

```text
            __ \ | / __                             __ \ | / __
           '  '-\|/-'  '          \  |  /          '  '-\|/-'  '
            .--'/|\'--.            .---.            .--'/|\'--.
           '    ||    '         --(     )--        '    ||    '
                ||                 '---'                ||
                ||                /  |  \               ||
      ~-^-~-^-~-^-~-^-~-^-~-^-~-^-~-^-~-^-~-^-~-^-~-^-~-^-~-^-~-^-~-^-
```

## Exemplo completo

**Antes (com marcas de IA):**
> Recentemente passei cinco dias inesquecíveis em Lisboa, em outubro, e deixa eu te contar — essa cidade roubou completamente o meu coração. Desde o momento em que fiz check-in no meu charmoso hotel empoleirado no alto do histórico bairro de Alfama, eu sabia que estava em um lugar verdadeiramente especial.
>
> Sim, as famosas ladeiras são desafiadoras — com inúmeras escadas entre o hotel e todo o resto, minhas pernas certamente sentiram! — mas cada subida recompensa com vistas panorâmicas de tirar o fôlego que fazem tudo valer a pena.
>
> Nenhuma viagem estaria completa sem andar no icônico Elétrico 28, uma jornada de cerca de quarenta minutos dividida com muitos outros viajantes ansiosos para capturar a magia. E a comida? Simplesmente divina. Embora os pastéis de nata da Pastéis de Belém sejam um tesouro nacional, meu favorito absoluto veio de uma joia escondida na Graça, ainda quente do forno.
>
> Mas o que realmente torna Lisboa especial não são só as atrações — é a sensação. Caminhe um ou dois quarteirões acima das praças principais e você vai descobrir um lado mais calmo e autêntico da cidade, que convida a desacelerar e saborear cada momento.
>
> Além disso, o imperdível Castelo de São Jorge oferece vistas deslumbrantes sobre os telhados. As filas podem ser longas, mas a experiência vale absolutamente a pena para qualquer amante de história ou viajante curioso.
>
> Eu voltaria? Com certeza — na próxima vez, na primavera, e com sapatos melhores! Lisboa não é só um lugar para visitar; é um lugar para se apaixonar, de novo e de novo. ✨

**Depois:**
> Passei cinco dias em Lisboa em outubro. Meu hotel ficava no alto de Alfama, com um monte de escadas entre ele e todo o resto, e minhas pernas sentiram cada degrau. A vista lá de cima pagou a subida.
>
> Todo mundo manda andar no Elétrico 28, então andei. O trajeto levou uns quarenta minutos, e a maior parte do bonde era turista tirando foto pela janela. Os pastéis de nata da Pastéis de Belém são os famosos, mas o meu preferido veio de um lugar na Graça, ainda quente do forno.
>
> A parte de Lisboa de que mais gostei começa um ou dois quarteirões acima das praças principais, onde as ruas ficam quietas e ninguém tem pressa. O Castelo de São Jorge tem uma boa vista dos telhados e uma fila longa para chegar a ela.
>
> Eu voltaria, na primavera da próxima vez, e com sapatos melhores.

**Depois, no Modo Boca Solta (dose leve):**
> Passei cinco dias em Lisboa em outubro. Meu hotel ficava no alto de Alfama, com um monte de escadas entre ele e todo o resto, e minhas pernas sentiram cada degrau. A vista lá de cima pagou a subida.
>
> Todo mundo manda andar no Elétrico 28, então fui dar esse rolê. O trajeto levou uns quarenta minutos, e a maior parte do bonde era turista tirando foto pela janela. Os pastéis de nata da Pastéis de Belém são os famosos, mas o meu preferido veio de um lugar na Graça, ainda quente do forno.
>
> A parte de Lisboa que mais curti começa um ou dois quarteirões acima das praças principais, onde as ruas ficam quietas e ninguém tem pressa. O Castelo de São Jorge tem uma boa vista dos telhados e uma fila longa para chegar a ela.
>
> Eu voltaria numa boa, na primavera da próxima vez, e com sapatos melhores.

A dose leve muda pouco de propósito: três gírias no texto inteiro, e o resto fica igual à versão limpa.

```text
 _________________________________________________________________________
  \ B / \ O / \ C / \ A / \ * / \ D / \ E / \ * / \ O / \ U / \ R / \ O /
   \ /   \ /   \ /   \ /   \ /   \ /   \ /   \ /   \ /   \ /   \ /   \ /
    v     v     v     v     v     v     v     v     v     v     v     v
```

## Fontes e referências

- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), mantido pelo [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup), é a origem da lista de padrões.
- Um corpus de 215 mil palavras de prosa brasileira editada forneceu o perfil de ritmo, pontuação, vocabulário e registro. Só as medidas agregadas entram no pacote; nenhum trecho dos textos.
- Pedro Lucas Castro de Andrade, Renato Moraes Silva e Thiago Alexandre Salgueiro Pardo, ["Caracterização lexical e sintática de notícias falsas em português produzidas por humanos e por máquinas"](https://aclanthology.org/2026.propor-2.22.pdf), PROPOR 2026. O estudo compara notícias falsas escritas por pessoas e geradas por modelo e encontra, no texto de máquina, palavras mais longas, mais adjetivos e bem menos variação de tamanho de frase. Vale para aquele gênero e aquele modelo; aqui serve de apoio ao padrão das frases de régua.
- Fast Company Brasil, ["Esqueça o travessão: esses sinais entregam se um texto foi feito por IA"](https://fastcompanybrasil.com/ia/esqueca-o-travessao-esses-sinais-entregam-se-um-texto-foi-feito-por-ia/), e O Povo, ["O travessão não pertence ao ChatGPT"](https://mais.opovo.com.br/reportagens-especiais/2026/05/26/o-travessao-nao-pertence-ao-chatgpt-nem-qualquer-outro-recurso-da-lingua-portuguesa.html), sobre por que o travessão sozinho não prova nada.
- A ideia de escrever como quem lava roupa (molhar, torcer, bater, enxaguar até a palavra ficar limpa) é atribuída a Graciliano Ramos, numa entrevista de 1948. É o espírito da casa.
- O nome é uma piscadela para o bicheiro de dentadura de ouro de Nelson Rodrigues. Dele só pegamos o nome.
- O Boca de Ouro deriva do [Humanizer](https://github.com/blader/humanizer), de Siqi Chen (blader), distribuído sob licença MIT.

## Histórico de versões

Veja [CHANGELOG.md](CHANGELOG.md).

## Licença

MIT

Se o Boca de Ouro te ajudou, uma estrela ajuda outras pessoas a encontrá-lo.
