# Changelog

## 1.1.0

Versão mais brasileira, com modo de gíria e benchmark.

- **Modo Boca Solta.** Quando pedirem texto com gíria, a skill escreve ou reescreve em três doses (leve, coloquial, regional), com dez regras: uma região por vez, gíria tem idade, fato e número intactos, sem caricatura, sem palavra que rebaixe grupo de gente.
- **Repertório de gírias** em `references/girias.md`, com mais de 350 entradas: coringas nacionais, internet e geração Z, seis regiões, futebol, boteco, dinheiro e firma, expressões idiomáticas e palavras saborosas (borogodó, ziriguidum, fuzuê, escafeder-se), cada uma com sentido e validade, mais uma lista de palavras para usar com cuidado.
- **Como ativar cada modo.** O README ganhou a seção "Modos e como ativar", com o comando de cada dose e o mesmo texto reescrito nas três; o exemplo completo ganhou uma versão em dose leve; o `SKILL.md` passou a dizer que "boca solta" sem dose é a coloquial.
- **Divisores em ASCII art** no README: boca com dente de ouro, bandeirinhas, calçadão, cafezinho, pandeiro e coqueiros separam as seções.
- **Três padrões novos**, 30 no total: §9 Frases de régua, §21 Tradutês e §22 Papo de coach e LinkedInês.
- **Nomes com sotaque.** §3 virou Filosofia de para-choque, §4 Enrolação antes do ponto, §6 Conectivos de redação do Enem, §10 Travessão para tudo, §11 Em cima do muro, §12 Burocratês e gerundismo, §18 Papo de folheto, §30 Chover no molhado. As seções A, C e F também mudaram de nome.
- **Listas ampliadas.** §2 ganhou a pergunta que o texto responde sozinho e "Fica o aprendizado"; §4, a abertura panorâmica ("Em um mundo cada vez mais"); §12, as fórmulas de ofício ("Prezados colaboradores", "Querido(a) doador(a)"); §18, "feito com amor" e "garanta já o seu"; §24, o título de fórmula ("X: um guia completo"); §26, a empatia de SAC ("Entendemos a sua frustração").
- **Limpar não é secar.** A seção de voz passa a proteger o calor de cada gênero e a proibir sentimento fabricado. A versão final cobra ritmo: se mais de uma em cada quatro frases tem até seis palavras, o texto está picado. Autoria conta como fato, e fato dito duas vezes fica uma vez só.
- **Benchmark** em cinco rodadas cegas, descrito em `BENCHMARK.md`, incluindo as duas rodadas em que o rascunho perdeu para um pedido simples e o que mudou por causa disso.
- **Banner** em ASCII no `SKILL.md` e no `README.md`.
- **Referências.** O README passa a citar o estudo de Andrade, Silva e Pardo (PROPOR 2026) sobre texto de máquina em português.
- Validador: limite de 9.000 palavras e checagem do repertório de gírias.
- Mapeamento de números da 1.0.0 para a 1.1.0: 1 a 8 iguais; 9→10, 10→11, 11→12, 12→13, 13→14, 14→15, 15→16, 16→17, 17→18, 18→19, 19→20, 20→23, 21→24, 22→25, 23→26, 24→27, 25→28, 26→29, 27→30. Novos: 9, 21, 22.

## 1.0.0

Primeira versão do Boca de Ouro, derivada do Humanizer 3.1.0 (Siqi Chen, MIT) e reescrita para o português brasileiro.

- Skill, README, manifestos e descrições reescritos em PT-BR. Nome do plugin: `boca-de-ouro`. Autor: Denis Chamas.
- 27 padrões, numerados por força. Dois padrões do original que só valem para o inglês saíram (pares com hífen, aspas curvas) e dois entraram: **§6 Conectivos de redação escolar** ("Além disso", "Nesse sentido", "Dessa forma", "Em suma", "Vale ressaltar") e **§11 Nominalização e gerundismo**. **§22 Pontuação importada do inglês** substitui o padrão de aspas curvas, que em português não é marca: a prosa editada brasileira usa aspas curvas mais que retas.
- Toda lista de palavras vigiadas foi refeita para o português: palavras-cacoete (§13), importância inflada (§14), linguagem de folheto (§17), autoridade emprestada (§18), resíduo de chatbot (§23), ressalvas de conhecimento (§24). §19 ganhou "possui", "conta com", "dispõe de", "realizar", "utilizar" e "o mesmo" como pronome.
- Regra do travessão (§9) recalibrada: em português o travessão com espaços é normal (3 por mil palavras na prosa editada), então a marca passa a ser o excesso, o travessão longo colado às palavras e a falta de vírgula, parêntese e dois-pontos em volta. A versão final mira a taxa da prosa editada em vez de zero.
- Nova seção "Como a prosa brasileira editada se comporta", com números medidos num corpus de 215 mil palavras de prosa brasileira editada: distribuição de tamanho de frase, algarismos por mil palavras, verbos de atribuição de fala, frequência de conectivos, pontuação e registro (para/pra, próclise, tem/possui, tempos verbais). A etapa de revisão passa a cobrar ritmo desigual.
- Nota sobre texto em outra língua: os padrões valem, a lista de palavras muda.
- Validador: nome do plugin, título da seção de padrões do README e limite de palavras (7.000, porque o português é mais longo e a skill ganhou o perfil do corpus).
- Mapeamento de números do Humanizer 3.1.0 para o Boca de Ouro 1.0.0: 1→1, 2→2, 3→3, 4→4, 5→5, 6→7, 7→8, 8→9, 9→10, 10→removido, 11→12, 12→13, 13→14, 14→15, 15→16, 16→17, 17→18, 18→19, 19→20, 20→21, 21→removido, 22→23, 23→24, 24→25, 25→26, 26→27. Novos: 6, 11, 22.

Para o histórico anterior a esta versão, veja o [CHANGELOG do Humanizer](https://github.com/blader/humanizer/blob/main/CHANGELOG.md).
