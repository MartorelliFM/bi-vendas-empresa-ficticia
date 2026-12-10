# Dashboard Analítico de Vendas Globais — Power BI

![Visualização do Dashboard](dashboard-vendas.jpg)

Repositório com o dashboard interativo de análise de vendas globais desenvolvido em Power BI, utilizando uma base de dados fictícia de varejo internacional.

---

## 📌 Visão Geral do Projeto
Este painel foi criado para fornecer à liderança executiva uma visão consolidada e dinâmica da operação de vendas ao redor do mundo, permitindo analisar volumes transacionados, descontos aplicados, prioridades logísticas e penetração geográfica de mercado.

---

## 📊 Perguntas de Negócio Respondidas

1. **Qual o valor total vendido?**
   - **Resultado:** **R$ 12,64 milhões** em vendas globais acumuladas.
   - **Visual:** Cartão de KPI em destaque no canto superior direito.

2. **Quantas vendas foram realizadas por categoria de produto?**
   - **Resultado:** **Suprimentos** lidera com folga com **31,27 mil** vendas (60,97%), seguida por **Tecnologia** com **10,14 mil** (19,77%) e **Móveis** com **9,88 mil** (19,26%).
   - **Visual:** Gráfico de Pizza centralizado.

3. **Quantas vendas foram realizadas por país considerando a prioridade de entrega?**
   - **Resultado:** Os **Estados Unidos (United States)** lideram o volume total com **9,99 mil** vendas, com forte predominância da prioridade **Média (5,7 mil)** e **Alta (3,1 mil)**. Austrália (2,84 mil), França (2,83 mil) e México (2,64 mil) seguem no ranking. Em todos os maiores mercados, os pedidos de prioridade Média representam a maior fatia.
   - **Visual:** Gráfico de Barras Empilhadas.

4. **Qual foi a média de desconto nas vendas por subcategoria de produto?**
   - **Resultado:** A subcategoria **Tables** apresenta a maior agressividade promocional com média de **0,29 (29%)**, seguida por **Binders (0,18 / 18%)**, **Machines (0,17 / 17%)** e **Chairs (0,16 / 16%)**.
   - **Visual:** Gráfico de Barras Horizontais ordenado por média de desconto.

5. **Quais países tiveram maior média de valor de venda?**
   - **Resultado:** Concentração de tíquetes médios elevados visível na África, Europa e Ásia.
   - **Visual:** Mapa de Bolhas interativo com filtro focado em países com média superior a **400**.

---

## ⚙️ Funcionalidades e Interatividade
- **Filtros Dinâmicos (Painel Lateral):** Segmentação interativa por **Ano**, **Segmento de Cliente** (*Consumidor*, *Corporativo*, *Home Office*) e **País**.
- **Filtro de Corte no Mapa:** Regra para exibir apenas países com ticket médio acima de 400.
- **Identidade Visual Customizada:** Layout moderno em container cards com tons corporativos de azul, otimizando a leitura de dados.

---

## 🛠️ Tecnologias Utilizadas
- **Power BI Desktop** (Modelagem, DAX e Visualização)
- **Power Query** (Tratamento e limpeza dos dados)
- **GitHub Desktop** (Controle de versão e publicação do portfólio)