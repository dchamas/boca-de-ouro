# Guia para agentes

Este arquivo explica como mudar o Boca de Ouro sem quebrar o pacote nem o prompt.

## O que o repositório contém

Boca de Ouro é uma skill de agente escrita em Markdown. `SKILL.md` é o prompt que os agentes leem. Não há etapa de build.

Mantenha a skill portátil. Não escreva instruções que a prendam a uma ou duas ferramentas de agente.

## Arquivos principais

- `SKILL.md` é a fonte da verdade e o único arquivo de skill do repositório. Contém metadados YAML portáteis, uma explicação de por que texto de IA soa como soa, o perfil medido da prosa brasileira editada e padrões numerados em seis seções, do mais forte ao mais fraco.
- Os divisores entre as seções do README são ASCII art em blocos `text`. São só decoração; mantenha em ASCII puro e com até 78 colunas.
- `references/girias.md` é o repertório do Modo Boca Solta: gírias, expressões e palavras saborosas, com sentido e validade. O `SKILL.md` manda ler esse arquivo antes de escrever com gíria.
- `README.md` explica instalação, uso e padrões.
- `BENCHMARK.md` registra como a versão foi testada e o que os testes mudaram.
- `CHANGELOG.md` guarda as notas de versão, da mais nova para a mais antiga. Notas antigas mantêm os números de padrão da versão delas.
- `.claude-plugin/plugin.json` descreve o plugin do Claude e aponta o carregador de skills para o `SKILL.md` da raiz.
- `.claude-plugin/marketplace.json` permite adicionar este repositório como marketplace do Claude.
- `.cursor-plugin/plugin.json` descreve o plugin do Cursor. Omita o caminho `skills` para o Cursor carregar o `SKILL.md` da raiz.
- `agents/openai.yaml` guarda nome de exibição, descrição curta e prompt padrão para agentes compatíveis com a OpenAI.
- `scripts/validate-package.py` confere os arquivos do pacote e os valores compartilhados.

## Regras para mudanças

Mantenha `SKILL.md` e `README.md` em sincronia.

- **Padrões:** Os padrões são numerados de 1 em diante, sem buracos, do mais forte e frequente para o mais fraco. Uma marca nova só ganha padrão próprio quando nenhum padrão existente já a implica; prefira dobrá-la num padrão existente. Se adicionar, remover ou renumerar um padrão, atualize as tabelas do README, o título da seção do README e toda referência com §. O validador deduz a contagem dos títulos e confere se os nomes do README batem com os da skill.
- **Versão:** Use a mesma versão em `SKILL.md` (`metadata.version`), no primeiro título do `CHANGELOG.md`, em `.claude-plugin/plugin.json` e em `.cursor-plugin/plugin.json`. Não adicione um campo `version` de nível superior na skill.
- **Compatibilidade:** Mantenha as instruções de instalação e uso neutras entre agentes. Claude Code, Cursor, OpenCode e Codex são exemplos, não limites.
- **Descrição:** Os manifestos usam a primeira frase da descrição do `SKILL.md`.
- **Tamanho:** Cada palavra do `SKILL.md` é lida a cada uso. O validador limita a 9.000 palavras; uma mudança que acrescenta palavras precisa merecê-las.
- **Números do corpus:** Os números da seção "Como a prosa brasileira editada se comporta" e dos padrões vêm de um corpus de prosa brasileira editada. Só medidas agregadas entram no pacote; nunca inclua trecho dos textos. Se mudar um número, meça de novo; não ajuste no olho.
- **Gírias:** Toda entrada nova em `references/girias.md` leva sentido e marca de validade (corrente, jovem, datada, regional, cuidado). Palavra com carga pejorativa, religiosa ou histórica vai para a seção 7, com o motivo. Não misture o repertório no `SKILL.md`.
- **Benchmark:** Mudança de comportamento na skill pede nova rodada cega com textos novos. Registre também a rodada que perdeu.
- **Histórico:** Acrescente uma nota curta no `CHANGELOG.md` para qualquer mudança de comportamento ou correção pouco óbvia.
- **Checagens:** Antes de publicar, rode `python3 scripts/validate-package.py`, `npx skills add . --list` e `claude plugin validate .`.

## Estilo de escrita

Use linguagem simples em comentários de código, prompts, documentação, descrições, mensagens de validação e relatórios de progresso. E pratique o que a skill prega: nada de "Além disso", trinca decorativa ou "fundamental".

- Comece pelo ponto principal.
- Use palavras comuns e voz ativa.
- Frases e parágrafos curtos.
- Um termo só para a mesma coisa.
- Use "deve" para requisito.
- Use títulos, listas e tabelas quando ajudam o leitor.
- Tire palavra repetida ou desnecessária.
- Limite siglas e explique termos técnicos.
- Evite dupla negação.
- Mantenha identificadores, comandos, caminhos, campos de schema, citações, expressões vigiadas e exemplos que carregam comportamento exatamente como estão.
- Mantenha o sentido técnico inteiro.

## Editando a skill

- Mantenha os metadados YAML válidos.
- Trate o prompt abaixo dos metadados como o produto.
- Prefira uma instrução curta e clara a mais uma exceção ou explicação repetida.
