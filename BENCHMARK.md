# Benchmark da versão 1.1.0

Este arquivo conta como a versão 1.1.0 foi testada, o que ganhou, o que perdeu e o que mudou por causa disso. Os números são pequenos e os juízes são modelos. Leia como indício, não como prova.

## Método

1. **Textos de entrada.** Um agente que não conhecia a skill escreveu textos em português "do jeito que um chatbot responde por padrão", a partir de uma lista de fatos: post de LinkedIn, anúncio, e-mail interno, verbete, resposta em revisão de código, descrição de pousada, aviso de escola, carta de apresentação, notas de versão, "sobre nós", pedido de doação, feedback, release, legenda, aviso de síndico, bio, resposta a reclamação, post-mortem, boletim de bairro, agradecimento de casamento, página de produto, e-mail de professora, README, comunicado de RH, convite e recusa de projeto. Cada rodada usou textos novos, salvo a rodada 4.
2. **Condições.** Cada texto foi reescrito por agentes separados, um por condição:
   - *pedido simples*: "Reescreva este texto para soar natural e humano, sem mudar os fatos", sem skill nenhuma;
   - *1.0.0*: a skill da versão anterior;
   - *1.1.0*: a skill desta versão, no estado em que estava em cada rodada.
3. **Julgamento cego.** As versões de cada texto foram embaralhadas com rótulos A, B, C, D (ordem diferente por texto) e entregues a dois juízes que só viam os textos e a lista de fatos: uma "editora com vinte anos de redação" e um "leitor desconfiado de texto de IA". Cada um ordenou as versões, deu nota de 1 a 10 e listou fato faltando e detalhe inventado.
4. **Métricas automáticas.** Um script contou conectivos de redação, palavras-cacoete, trincas, exclamações, emojis, negrito, tamanho de frase e fatos mantidos.

## Resultados

### Rodada 1: 8 textos, 16 julgamentos

| Condição | Posição média (1 a 4) | Nota média | 1º lugar |
|---|---|---|---|
| 1.1.0 (rascunho) | 1,44 | 7,94 | 11 |
| 1.0.0 | 2,19 | 7,38 | 2 |
| Pedido simples | 2,38 | 6,69 | 3 |
| Original de chatbot | 4,00 | 2,06 | 0 |

O rascunho perdeu no e-mail interno (ficou no "Prezados colaboradores", enquanto o pedido simples escreveu "Pessoal," e "Desculpem o transtorno") e no verbete (disse a mesma coisa duas vezes). Daí saíram o parágrafo sobre o calor de cada gênero, as fórmulas de ofício no §12 e a checagem de fato repetido.

### Rodada 2: 6 textos novos, 12 julgamentos

| Condição | Posição média | Nota média | 1º lugar |
|---|---|---|---|
| Pedido simples | 1,42 | 8,17 | 9 |
| 1.0.0 | 2,17 | 7,17 | 3 |
| 1.1.0 (rascunho) | 2,42 | 7,08 | 0 |
| Original de chatbot | 4,00 | 2,42 | 0 |

Derrota. Os juízes repetiram o mesmo diagnóstico: as versões da skill eram fiéis, mas picadas e sem voz; o pedido simples soava como "o dono do restaurante falando". As métricas confirmaram o picote: 39% das frases da skill tinham seis palavras ou menos, contra a meta de 13%. Uma das reescritas também trocou "reduzi" por "houve queda", apagando quem fez. Daí saíram a regra contra o texto picado, a autoria como fato e, na tentativa de dar voz, uma regra que mandava incluir uma frase de ponto de vista.

### Rodada 3: 6 textos novos, 12 julgamentos

| Condição | Posição média | Nota média | 1º lugar |
|---|---|---|---|
| Pedido simples | 1,83 | 7,50 | 5 |
| 1.0.0 | 1,92 | 7,50 | 5 |
| 1.1.0 (rascunho ajustado) | 2,25 | 6,92 | 2 |
| Original de chatbot | 4,00 | 2,17 | 0 |

O ritmo melhorou (desvio de tamanho de frase de 6,8 para 8,5; salto entre frases vizinhas de 7,1 para 9,7), mas a regra do ponto de vista saiu pela culatra: os juízes marcaram justamente as frases que ela produziu ("entendemos a sua frustração", "fica o aprendizado", "para quem vem depois de nós"). A regra foi removida. No lugar entrou o contrário: não fabricar sentimento, e essas frases viraram marcas vigiadas nos §2 e §26.

### Rodada 4: checagem de regressão, 12 textos das rodadas 2 e 3, 24 julgamentos

| Condição | Posição média (1 a 3) | Nota média | 1º lugar |
|---|---|---|---|
| 1.1.0 (final) | 1,29 | 7,79 | 18 |
| Pedido simples | 2,29 | 6,12 | 4 |
| 1.0.0 | 2,42 | 6,25 | 2 |

Não vale como prova: os ajustes foram feitos lendo os comentários dos juízes sobre estes mesmos textos. Serve só para ver que os defeitos apontados sumiram.

### Rodada 5: 8 textos novos, versão final contra o pedido simples, 16 julgamentos

| Condição | Preferida | Nota média | Detalhes inventados apontados |
|---|---|---|---|
| 1.1.0 (final) | 10 | 7,31 | 6 |
| Pedido simples | 6 | 6,62 | 16 |

A versão final ganhou em agradecimento de casamento, comunicado de RH, convite e recusa de projeto; perdeu em página de produto (deixou passar "Garanta a sua e venha descobrir novos caminhos") e em README. O slogan entrou na lista do §18 depois desta rodada, sem novo teste.

## Métricas automáticas

Rodada 1, por mil palavras:

| | Original | Pedido simples | 1.0.0 | 1.1.0 (rascunho) |
|---|---|---|---|---|
| Palavras-cacoete | 27,2 | 0,0 | 0,0 | 1,4 |
| Trincas | 8,2 | 2,0 | 4,1 | 1,4 |
| Exclamações | 9,5 | 3,0 | 0,0 | 0,0 |
| Emojis (total) | 6 | 0 | 0 | 0 |
| Negrito (total) | 23 | 15 | 3 | 1 |
| Fatos mantidos | 49/51 | 50/51 | 50/51 | 50/51 |

O "fato que falta" em todas as colunas é o nome da autora num post em primeira pessoa, que não precisa aparecer no texto.

## O que os números permitem dizer

- Qualquer reescrita ganha do texto original de chatbot: ele ficou em último em 40 de 40 julgamentos das rodadas 1 a 3.
- Entre a skill e um pedido simples a um bom modelo, a preferência dos juízes oscilou muito de rodada para rodada. A versão final ganhou a única rodada limpa em que foi testada, por 10 a 6. É uma vantagem pequena, medida uma vez.
- O ganho mais consistente da versão final foi de fidelidade: na rodada 5, os juízes apontaram 6 detalhes inventados nas reescritas da skill e 16 nas do pedido simples.
- A lição de método custou duas rodadas: skill que só manda cortar produz texto seco e picado, e leitor prefere texto com voz a texto limpo. Limpar não é secar.

## Limites

- Os juízes são modelos de linguagem da mesma família do modelo que reescreveu. Nenhuma pessoa avaliou os textos.
- Cada condição foi executada uma vez por rodada; não há medida de variação entre execuções.
- As amostras são pequenas (6 a 12 textos por rodada).
- Os textos de entrada foram gerados para parecer chatbot; texto real de usuário pode se comportar de outro jeito.
- O Modo Boca Solta não entrou no benchmark. Foi testado em quatro amostras lidas à mão (leve, coloquial, regional carioca e regional gaúcho), e as ambiguidades apontadas pelo próprio agente viraram ajustes nas regras e no repertório.
- Os ajustes feitos depois da rodada 5 (slogan de venda no §18, regras de contagem do Modo Boca Solta) não foram testados.
