# 📊 Miniguia de Estudos: Estatística Aplicada — Construído com NotebookLM

> Projeto desenvolvido para o desafio de projeto da **DIO**: "Aprendizagem Ativa com IA — Caderno Temático no NotebookLM".
> Autor: *[seu nome aqui]*

---

## 1. Contexto e Objetivos

### Contexto
Escolhi como assunto de interesse a **Estatística**, área na qual atuo profissionalmente. Meu propósito com este caderno temático não foi aprender o conteúdo do zero, mas sim usar o NotebookLM como uma ferramenta de **curadoria, revisão ativa e consolidação de conhecimento técnico**, testando até que ponto uma IA alimentada por fontes confiáveis consegue apoiar (e não substituir) o raciocínio estatístico.

O recorte temático escolhido dentro da Estatística foi:
**"Estatística Descritiva e Inferencial aplicada à Ciência de Dados"** — cobrindo desde medidas de tendência central e dispersão até testes de hipótese, intervalos de confiança e distribuições de probabilidade, com foco em interpretação prática (não apenas fórmulas).

### Objetivos de estudo
- [ ] Revisar e consolidar os principais conceitos de estatística descritiva e inferencial usados no dia a dia de análise de dados.
- [ ] Praticar a diferenciação entre conceitos que costumam ser confundidos (ex.: p-valor vs. nível de significância; correlação vs. causalidade; erro amostral vs. viés).
- [ ] Testar a capacidade do NotebookLM de **responder apenas com base nas fontes carregadas** (grounded answers), evitando alucinações.
- [ ] Criar um conjunto de prompts reutilizáveis para revisões futuras (ex.: antes de entrevistas técnicas ou provas de certificação).
- [ ] Documentar o processo de engenharia de prompt como evidência de raciocínio técnico para o portfólio.

---

## 2. Curadoria de Fontes

Fontes abertas selecionadas e carregadas no NotebookLM (formato texto/PDF). Critério de seleção: material gratuito, de instituições ou autores reconhecidos, com boa densidade conceitual e sem paywall.

| # | Fonte | Tipo | Link | Por que foi escolhida |
|---|-------|------|------|------------------------|
| 1 | **OpenIntro Statistics** (livro-texto aberto, 4ª edição) | PDF | https://www.openintro.org/book/os/ | Referência clássica, gratuita, usada em cursos universitários; cobre descritiva e inferencial com boa didática |
| 2 | **Think Stats** (Allen B. Downey) | PDF/HTML | https://greenteapress.com/wp/think-stats-2e/ | Aborda estatística com viés computacional (Python), aproxima teoria de aplicação prática em dados |
| 3 | **Seeing Theory** (Brown University) | Site/artigo | https://seeing-theory.brown.edu/ | Visualizações interativas de conceitos de probabilidade e inferência, útil para checar entendimento intuitivo |
| 4 | **Khan Academy — Estatística e Probabilidade** | Artigos/transcrições | https://pt.khanacademy.org/math/statistics-probability | Material em português, bom para comparar terminologia PT-BR usada no dia a dia |
| 5 | **IBGE — Conceitos e Métodos** (documentação metodológica) | PDF | https://www.ibge.gov.br/ | Fonte nacional oficial, útil para checar como estatística descritiva é aplicada em pesquisas reais no Brasil |

> 💡 *Observação: ao carregar PDFs grandes (como o OpenIntro), o NotebookLM funciona melhor se você também carregar capítulos separadamente quando quiser perguntas muito específicas — ver seção de troubleshooting abaixo.*

---

## 3. Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Aqui documento o processo real de tentativa e erro — não só os prompts que funcionaram, mas os que falharam e por quê.

### 3.1 Perguntas estratégicas elaboradas

**Prompt 1 — Diferenciação conceitual**
```
Com base apenas nas fontes carregadas, explique a diferença entre
"erro padrão" e "desvio padrão", usando um exemplo prático de uma
pesquisa amostral. Cite de qual fonte veio cada definição.
```
- **Resposta obtida:** o NotebookLM trouxe uma explicação correta, citando o OpenIntro para a definição formal e o Think Stats para o exemplo aplicado.
- **Dificuldade encontrada:** na primeira tentativa (sem pedir citação da fonte), a IA misturou terminologia de duas fontes diferentes de forma inconsistente. **Correção:** adicionar explicitamente "cite a fonte" no prompt resolveu o problema de mistura de terminologia.

**Prompt 2 — Teste de hipótese**
```
Um caderno de estudos aplicado: crie um passo a passo de como
conduzir um teste de hipótese para comparação de duas médias,
apontando em qual fonte cada etapa está descrita.
```
- **Resposta obtida:** passo a passo estruturado (formulação de H0/H1, escolha do teste, cálculo da estatística, decisão via p-valor).
- **Dificuldade encontrada:** a resposta inicial usou notação de teste t sem especificar quando usar teste pareado vs. não pareado. **Correção:** precisei fazer um prompt de *follow-up* pedindo "adicione o critério de escolha entre teste pareado e independente, com base na fonte 1".

**Prompt 3 — Simulação de pergunta de entrevista**
```
Aja como um entrevistador técnico de vaga de Analista de Dados.
Faça 5 perguntas sobre estatística inferencial baseadas nas fontes
carregadas, do nível básico ao avançado.
```
- **Resposta obtida:** perguntas úteis, mas duas delas fugiam do conteúdo das fontes carregadas (a IA "complementou" com conhecimento geral).
- **Dificuldade encontrada:** essa foi a principal "cicatriz" do projeto — o NotebookLM, mesmo com fontes carregadas, às vezes extrapola quando o prompt pede um papel (role-play) muito aberto. **Correção:** adicionar a restrição explícita *"baseie-se exclusivamente no conteúdo das fontes; se não houver base suficiente, diga isso"* reduziu bastante a extrapolação.

**Prompt 4 — Glossário automático**
```
Extraia das fontes carregadas uma lista de 15 termos técnicos de
estatística com suas definições resumidas em até 2 linhas cada.
```
- **Resposta obtida:** boa base para o glossário final (ver seção 4.2).
- **Dificuldade encontrada:** algumas definições vieram longas demais. **Correção:** reformulei para "defina em no máximo 20 palavras por termo", o que melhorou a objetividade.

### 3.2 Variações de prompt testadas (resumo comparativo)

| Variação | O que mudou | Resultado |
|---|---|---|
| Sem pedir citação de fonte | Prompt genérico | Risco de mistura/alucinação de conceitos |
| Com "cite a fonte" | Adicionada exigência de citação | Respostas mais confiáveis e verificáveis |
| Role-play aberto (entrevistador) | Pedido de simulação sem restrição | IA extrapolou além das fontes |
| Role-play com restrição de escopo | Adicionado "baseie-se exclusivamente nas fontes" | Extrapolação reduzida significativamente |
| Pedido de definição livre | Sem limite de tamanho | Definições longas, pouco úteis para revisão rápida |
| Pedido de definição com limite de palavras | Limite de 20 palavras | Glossário mais enxuto e reutilizável |

### 3.3 Principais aprendizados sobre engenharia de prompt
1. **Restringir explicitamente ao escopo das fontes** é o ajuste que mais reduz alucinação no NotebookLM.
2. **Pedir citação da fonte dentro do próprio prompt** funciona melhor do que pedir depois, como correção.
3. **Role-play (ex.: "aja como entrevistador")** é poderoso, mas precisa vir acompanhado de restrição de escopo, senão a IA volta a usar conhecimento geral.
4. **Definir limite de tamanho/formato da resposta** (nº de palavras, nº de itens) evita respostas genéricas demais para revisão rápida.

---

## 4. Miniguia de Estudo (Entrega Final)

### 4.1 Resumos estruturados

**a) Estatística Descritiva**
- Medidas de tendência central: média, mediana, moda — e quando cada uma é mais robusta (ex.: mediana é mais robusta a outliers).
- Medidas de dispersão: variância, desvio padrão, amplitude interquartil.
- Distribuição dos dados: assimetria (skewness) e curtose, e como identificá-las em histogramas/boxplots.

**b) Probabilidade e Distribuições**
- Distribuição normal: propriedades, regra empírica (68-95-99.7).
- Distribuições binomial e de Poisson: quando usar cada uma (eventos discretos, contagens, sucesso/fracasso).
- Teorema Central do Limite: por que a distribuição amostral da média tende à normalidade mesmo quando a população não é normal.

**c) Estatística Inferencial**
- Estimação por intervalo de confiança: interpretação correta (não é "a probabilidade do parâmetro estar no intervalo", e sim a confiança no *método*).
- Teste de hipóteses: H0/H1, erro tipo I e tipo II, p-valor, nível de significância (α).
- Comparação entre grupos: teste t (pareado vs. independente), ANOVA para mais de dois grupos.
- Correlação vs. causalidade: por que uma correlação forte não implica relação causal.

### 4.2 Glossário

| Termo | Definição resumida |
|---|---|
| **Média** | Soma dos valores dividida pela quantidade de observações. |
| **Mediana** | Valor central de um conjunto ordenado de dados. |
| **Desvio padrão** | Medida de dispersão em torno da média, na mesma unidade dos dados. |
| **Erro padrão** | Estimativa da variabilidade de uma estatística amostral (ex.: da média) entre amostras. |
| **P-valor** | Probabilidade de observar um resultado tão extremo quanto o obtido, assumindo H0 verdadeira. |
| **Nível de significância (α)** | Limiar pré-definido para rejeitar H0 (geralmente 0,05). |
| **Erro Tipo I** | Rejeitar H0 quando ela é verdadeira (falso positivo). |
| **Erro Tipo II** | Não rejeitar H0 quando ela é falsa (falso negativo). |
| **Intervalo de confiança** | Faixa de valores plausíveis para um parâmetro populacional, associada a um nível de confiança. |
| **Teorema Central do Limite** | A distribuição amostral da média tende à normal conforme n aumenta, independente da distribuição original. |
| **Correlação** | Medida da associação linear entre duas variáveis (não implica causalidade). |
| **Viés amostral** | Distorção sistemática causada por uma amostra não representativa da população. |
| **Distribuição normal** | Distribuição contínua simétrica em forma de sino, descrita por média e desvio padrão. |
| **ANOVA** | Teste estatístico para comparar médias entre três ou mais grupos. |
| **Outlier** | Valor atípico que se distancia significativamente do restante dos dados. |

### 4.3 Prompts reutilizáveis (para futuras revisões)

```
1. "Com base apenas nas fontes carregadas, explique [conceito X]
   com um exemplo prático e cite a fonte usada."

2. "Compare [conceito A] e [conceito B], destacando os principais
   pontos de confusão entre eles, com base nas fontes carregadas."

3. "Crie um quiz de 5 perguntas de múltipla escolha sobre [tema],
   baseado exclusivamente no conteúdo das fontes. Inclua o gabarito
   comentado."

4. "Monte um passo a passo prático para resolver [tipo de problema
   estatístico], indicando em qual fonte cada etapa está descrita."

5. "Resuma o capítulo/seção sobre [tema] em no máximo 10 linhas,
   focando em aplicação prática e não apenas em fórmulas."

6. "Liste os erros conceituais mais comuns sobre [tema], segundo as
   fontes carregadas, e como evitá-los."
```

---

## 5. Estrutura do Repositório

```
miniguia-estudos-estatistica/
├── README.md          ← este arquivo, com todo o conteúdo do desafio
└── fontes/             ← (opcional) cópias/links das fontes usadas
```

---

## 6. Conclusão

Este projeto demonstrou que o NotebookLM é uma ferramenta valiosa de **aprendizagem ativa** quando usado com prompts bem restritos ao escopo das fontes — mas que ainda exige supervisão crítica, especialmente em respostas mais abertas (role-play) ou quando a resposta correta depende de nuance técnica (ex.: qual teste estatístico usar em cada cenário). A principal competência exercitada não foi "saber estatística", mas sim **saber perguntar, verificar e refinar** — uma habilidade cada vez mais relevante para profissionais da área.
