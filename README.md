# 📊 Miniguia de Estudos: Controle Estatístico de Processos (CEP) aplicado à Ciência de Dados

> Projeto desenvolvido para o desafio de projeto da DIO — **"Explorando a IA como Ferramenta de Aprendizagem Ativa"** — utilizando o NotebookLM como Caderno Temático de estudos.

---

## 1. Contexto e Objetivos

**Assunto escolhido:** Controle Estatístico de Processos (CEP), com foco em cartas de controle (Shewhart, CUSUM e EWMA) e sua aplicação moderna em pipelines de dados e monitoramento de modelos de Machine Learning (model drift / data drift).

**Por que esse tema?**
Como estatístico, atuo com modelagem, séries temporais e análise multivariada, e o CEP é uma ponte natural entre a estatística clássica de qualidade e problemas atuais de monitoramento de dados e modelos em produção. Este caderno temático foi criado para consolidar e atualizar meu conhecimento sobre o assunto, unindo teoria clássica a aplicações contemporâneas.

**Objetivos de estudo:**
- Revisar os fundamentos teóricos das principais cartas de controle (X̄-R, CUSUM, EWMA) e suas premissas estatísticas.
- Entender critérios de detecção de causas especiais de variação (regras de Nelson/Western Electric).
- Investigar como os princípios do CEP são adaptados para detecção de *drift* em modelos de Machine Learning.
- Construir um glossário técnico bilíngue (PT/EN) de termos usados tanto em qualidade industrial quanto em MLOps.
- Produzir um conjunto de prompts reutilizáveis para acelerar futuras revisões do tema.

---

## 2. Curadoria de Fontes

Fontes abertas selecionadas, carregadas no NotebookLM em formato PDF ou texto:

1. **NIST/SEMATECH e-Handbook of Statistical Methods — Cap. 6: Process or Product Monitoring and Control**
   Link: https://www.itl.nist.gov/div898/handbook/pmc/pmc.htm
2. **Montgomery, D. C. — "Introduction to Statistical Quality Control" (capítulos introdutórios disponíveis em preview acadêmico)**
   Link: https://www.google.com/books/edition/Introduction_to_Statistical_Quality_Con/

   *(observação: usar apenas o material de acesso aberto/preview permitido pelo editor)*
3. **Artigo acadêmico (acesso aberto) sobre EWMA e CUSUM aplicados a monitoramento de qualidade**
   Link: https://www.researchgate.net/ *(inserir link específico do artigo selecionado)*
4. **Documentação/artigo sobre Data Drift e Concept Drift em Machine Learning (Evidently AI Docs)**
   Link: https://www.evidentlyai.com/ml-in-production/data-drift
5. **Western Electric Rules — referência aberta consolidada (Wikipedia/artigo de qualidade)**
   Link: https://en.wikipedia.org/wiki/Western_Electric_rules

> ⚠️ **Ação necessária:** substitua os links acima pelos PDFs/URLs reais que você efetivamente carregou no seu NotebookLM antes de publicar o repositório.

---

## 3. Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Documentação do processo iterativo de construção de prompts no NotebookLM.

### 3.1 Perguntas estratégicas elaboradas

- "Quais são as premissas estatísticas por trás da carta X̄-R e o que acontece quando elas são violadas?"
- "Compare CUSUM e EWMA em termos de sensibilidade a pequenos desvios de média."
- "Como as regras de Western Electric se traduzem em heurísticas de detecção de anomalia em séries temporais de métricas de modelo?"
- "Existe uma analogia direta entre 'causa especial de variação' no CEP e 'data drift' em ML? Onde a analogia falha?"

### 3.2 Variações de prompt testadas

| Versão | Prompt | Resultado | Ajuste feito |
|---|---|---|---|
| v1 | "Explique CUSUM" | Resposta genérica, sem cravar as fontes carregadas | Adicionado "com base nos documentos carregados" |
| v2 | "Com base nos documentos carregados, explique CUSUM e cite a página/seção de origem" | Resposta mais fundamentada, mas ainda superficial matematicamente | Pedido explícito de formalização matemática |
| v3 | "Com base nos documentos, apresente a formulação matemática do CUSUM, suas premissas e um exemplo numérico simples, citando a fonte" | Resposta completa e rastreável às fontes | Prompt final adotado como padrão |

### 3.3 Dificuldades encontradas (troubleshooting)

- **Alucinação de referência cruzada:** em respostas iniciais, o NotebookLM tentou complementar com conhecimento externo às fontes carregadas. *Solução:* adicionar instrução explícita "responda apenas com base nos documentos anexados".
- **Respostas genéricas demais:** perguntas abertas ("o que é CEP?") geravam respostas rasas. *Solução:* quebrar em subperguntas específicas e pedir exemplos numéricos.
- **Dificuldade em obter comparações estruturadas:** pedir "compare A e B" gerava texto corrido. *Solução:* solicitar explicitamente formato de tabela comparativa.
- **Termos técnicos em inglês vs. português:** always necessário pedir "traduza e explique o termo em português mantendo o termo original entre parênteses" para consolidar o glossário bilíngue.

---

## 4. Miniguia de Estudo (Entrega Final)

### 4.1 Resumo estruturado

**Fundamentos do CEP**
O Controle Estatístico de Processos monitora a variabilidade de um processo ao longo do tempo, distinguindo variação natural (causas comuns) de variação anômala (causas especiais), por meio de cartas de controle com limites estatísticos (tipicamente ±3 desvios-padrão).

**Cartas de controle principais**
- *X̄-R*: monitora média e amplitude de subgrupos; sensível a grandes desvios pontuais.
- *CUSUM*: acumula desvios em relação ao alvo; mais sensível a pequenas mudanças persistentes.
- *EWMA*: pondera observações recentes com peso maior; equilíbrio entre sensibilidade e robustez a ruído.

**Aplicação em Ciência de Dados**
Os mesmos princípios são usados para monitorar *data drift* (mudança na distribuição dos dados de entrada) e *concept drift* (mudança na relação entre entrada e saída) em modelos de ML em produção, geralmente com testes estatísticos (KS, PSI) no lugar das cartas clássicas, mas com a mesma lógica de "linha de base + limites de alerta".

### 4.2 Glossário de conceitos-chave

| Termo | Definição |
|---|---|
| Causa comum (common cause) | Variação inerente e esperada do processo |
| Causa especial (special cause) | Variação anômala, atribuível a um evento identificável |
| Limite de controle (control limit) | Fronteira estatística (geralmente ±3σ) que sinaliza anomalia |
| CUSUM | Carta de soma cumulativa dos desvios em relação ao alvo |
| EWMA | Média móvel ponderada exponencialmente |
| Data drift | Mudança na distribuição estatística dos dados de entrada de um modelo |
| Concept drift | Mudança na relação estatística entre variáveis de entrada e saída |
| Regras de Western Electric | Conjunto de heurísticas para identificar padrões não aleatórios em cartas de controle |

### 4.3 Prompts reutilizáveis para futuras revisões

```
1. "Com base apenas nos documentos carregados, explique [CONCEITO],
   incluindo formulação matemática, premissas e um exemplo numérico. Cite a fonte."

2. "Compare [CONCEITO A] e [CONCEITO B] em formato de tabela,
   destacando vantagens, desvantagens e cenários de uso recomendados."

3. "Traduza e explique o termo '[TERMO EM INGLÊS]' em português,
   mantendo o termo original entre parênteses, para uso em um glossário técnico."

4. "Gere 5 perguntas de revisão de nível avançado sobre [TÓPICO],
   com base apenas nos documentos carregados."

5. "Resuma este documento em até 200 palavras, focando exclusivamente
   nos pontos relevantes para [OBJETIVO DE ESTUDO]."
```

---

## 5. Tecnologias e Ferramentas Utilizadas

- [NotebookLM](https://notebooklm.google.com/) — Caderno temático com IA para curadoria de fontes
- Markdown — documentação do repositório
- GitHub — versionamento e portfólio

---

## 📌 Sobre este projeto

Repositório criado como parte do desafio de projeto da [DIO](https://www.dio.me/), com o objetivo de demonstrar o uso ativo e crítico da Inteligência Artificial como ferramenta de aprendizagem, aplicado a um tema de interesse profissional em Estatística e Ciência de Dados.
