# Olá, eu sou o Higor 👋

**Estudante de programação** · São Vicente, SP

Estou aprendendo a programar a partir do que vivo na consultoria de importação, onde trabalho como SDR. No dia a dia eu qualifico leads, acompanho follow-ups e converso com quem quer importar sobre o caminho inteiro: fornecedor, entrega e tributação. Foi organizando essa rotina que comecei a escrever código. Hoje construo ferramentas pequenas e completas, com interface, API, banco de dados e testes, em cima desses problemas.

Os projetos abaixo são o jeito que eu pratico: cada um nasce de uma situação do trabalho e foi escrito para eu conseguir explicar o problema, a decisão e o teste.

### O que a consultoria traz para o código

| O que aparece na consultoria | O que eu pratico em código |
| --- | --- |
| Depois da primeira conversa: "esse lead vale uma reunião agora?" | Escrever o critério de qualificação como regra explícita (de cinco perguntas ao BANT completo), com pesos visíveis e testes |
| Um lead raramente responde no primeiro contato | Modelar uma cadência de toques por canal e recalcular o próximo quando um toque atrasa |
| Um follow-up esquecido esfria o lead | Destacar o que vence **hoje** e o que já está **atrasado** |
| Cada conversa gera uma próxima ação com data | Guardar essas tarefas numa API, com filtro, prioridade e paginação |
| "Quanto custa, de verdade, importar?" | Mostrar a cascata de tributos passo a passo, sem fixar alíquota oficial |
| "Esse documento já chegou?" | Checklist por etapa com três estados, responsável, prazo e alerta de vencido |
| "O fornecedor mandou preço FOB. E agora?" | Transformar as regras Incoterms 2020 em dados tipados e comparar termos lado a lado, separando custo e risco |

### Projetos

Oito apps e um kit de interface, cada um no seu repositório, com CI no GitHub Actions (tipos, testes com cobertura, build, testes de ponta a ponta com Playwright e Lighthouse CI) e versão online no GitHub Pages. Todos os dados são fictícios e cada app traz aviso de que é material de estudo.

Os apps **conversam entre si pelo link**: o lead qualificado entra na cadência, e a rota do simulador gera o checklist de documentos e o cálculo de custo. Os dados vão num envelope versionado e validado, e o app de destino sempre pede confirmação antes de usar. Os apps com tela podem ser instalados no celular (PWA) e funcionam offline depois da primeira visita.

| App | Testes de unidade | E2E (Playwright) | Lighthouse desktop |
| --- | --- | --- | --- |
| simulador-rota-importacao | 127 | 5 | 100 · 100 · 100 · 100 |
| qualificador-de-leads | 47 | 5 | 100 · 100 · 100 · 100 |
| cadencia-de-prospeccao | 51 | 5 | 100 · 100 · 100 · 100 |
| checklist-documentos-importacao | 43 | 5 | 100 · 100 · 100 · 100 |
| comparador-incoterms | 44 | 5 | 100 · 100 · 100 · 100 |
| custo-importacao | 36 | 7 | 100 · 100 · 100 · 100 |
| central-de-leads | 27 | 4 | 100 · 100 · 100 · 100 |
| followup-api | 36 (integração) | — | — |
| kit-ui-portfolio | 32 | — | — |

<sub>Lighthouse: performance · acessibilidade · boas práticas · SEO, medidos em 05/12/2026 no build de produção. E2E contam as execuções no desktop e no celular.</sub>

#### Em destaque: simulador de rota China x Brasil

##### [simulador-rota-importacao](https://github.com/HimiDesenlace/simulador-rota-importacao)

Simulador gamificado de viabilidade de importação da China para o Brasil. O SDR ou o consultor responde a BANT; cada pilar batido libera um trecho da rota, e com os quatro o app gera a rota passo a passo e um resultado de viabilidade. Mapa com portos chineses, modais e 184 pontos de entrada no Brasil, ICMS por UF como sugestão editável, cenários lado a lado e cotação PTAX do Banco Central. Todos os dados têm fonte e data. A simulação cabe num link e leva os dados para o checklist e para o custo. Estudo didático, não cotação nem parecer fiscal.

[código](https://github.com/HimiDesenlace/simulador-rota-importacao) · **[▶ testar online](https://himidesenlace.github.io/simulador-rota-importacao/)**

![Rota animada China x Brasil](https://raw.githubusercontent.com/HimiDesenlace/simulador-rota-importacao/main/docs/rota-animada.gif)

**React · TypeScript · Vite** · 127 testes de unidade · 5 E2E · 5 ADRs

#### Para a rotina de SDR

##### [qualificador-de-leads](https://github.com/HimiDesenlace/qualificador-de-leads)

Cinco perguntas (modo simplificado) ou BANT completo com pesos visíveis classificam o lead em quente, morno ou frio, com motivo e próximo passo. Envia o lead para a cadência pelo link. Critério didático, definido por mim.

[código](https://github.com/HimiDesenlace/qualificador-de-leads) · **[▶ testar online](https://himidesenlace.github.io/qualificador-de-leads/)**

![Qualificando um lead](https://raw.githubusercontent.com/HimiDesenlace/qualificador-de-leads/main/docs/demo.gif)

**React · TypeScript** · regras puras · 47 testes · 5 E2E

##### [cadencia-de-prospeccao](https://github.com/HimiDesenlace/cadencia-de-prospeccao)

Toques planejados por canal, o que fazer hoje e o que atrasou; marcar um toque agenda o próximo. Recebe leads do qualificador e sugere a cadência pela temperatura.

[código](https://github.com/HimiDesenlace/cadencia-de-prospeccao) · **[▶ testar online](https://himidesenlace.github.io/cadencia-de-prospeccao/)**

![Cadência de prospecção](https://raw.githubusercontent.com/HimiDesenlace/cadencia-de-prospeccao/main/docs/demo.gif)

**React · TypeScript** · datas sem fuso · 51 testes · 5 E2E

##### [central-de-leads](https://github.com/HimiDesenlace/central-de-leads)

Quadro de leads e follow-ups com API Node + SQLite. Online roda em modo demonstração (dados no navegador, com aviso); a versão completa sobe com Docker ou no Render.

[código](https://github.com/HimiDesenlace/central-de-leads) · **[▶ testar online](https://himidesenlace.github.io/central-de-leads/)**

![Central de leads](https://raw.githubusercontent.com/HimiDesenlace/central-de-leads/main/docs/demo.gif)

**React · Node.js · TypeScript · SQLite · Docker** · 27 testes · 4 E2E

##### [followup-api](https://github.com/HimiDesenlace/followup-api)

API REST para as tarefas de follow-up: filtros por status, prioridade e vencimento, validação com Zod, SQL parametrizado, OpenAPI, Docker e Render.

[código](https://github.com/HimiDesenlace/followup-api)

**Node.js · Express · TypeScript · SQLite · Docker** · 36 testes de integração

#### Para a consultoria de importação

##### [custo-importacao](https://github.com/HimiDesenlace/custo-importacao)

Cascata de tributos (II, IPI, PIS, COFINS e ICMS por dentro) em centavos inteiros, PTAX do Banco Central com cache e modo offline, e busca de NCM num recorte datado da TEC (Camex e Siscomex) que sugere o II. Estudo, não cálculo oficial.

[código](https://github.com/HimiDesenlace/custo-importacao) · **[▶ testar online](https://himidesenlace.github.io/custo-importacao/)**

![Custo de importação](https://raw.githubusercontent.com/HimiDesenlace/custo-importacao/main/docs/demo.gif)

**React · TypeScript** · 36 testes · 7 E2E

##### [checklist-documentos-importacao](https://github.com/HimiDesenlace/checklist-documentos-importacao)

Documentos por etapa com três estados, responsável, prazo e alerta de vencido. Cria a operação a partir da rota do simulador, com embarque e chegada estimados.

[código](https://github.com/HimiDesenlace/checklist-documentos-importacao) · **[▶ testar online](https://himidesenlace.github.io/checklist-documentos-importacao/)**

![Checklist de documentos](https://raw.githubusercontent.com/HimiDesenlace/checklist-documentos-importacao/main/docs/demo.gif)

**React · TypeScript** · 43 testes · 5 E2E

##### [comparador-incoterms](https://github.com/HimiDesenlace/comparador-incoterms)

Incoterms 2020 lado a lado: quem paga e quem corre o risco em cada etapa, sugestão por cenário e quiz. Conferido no texto das regras da ICC; material de estudo.

[código](https://github.com/HimiDesenlace/comparador-incoterms) · **[▶ testar online](https://himidesenlace.github.io/comparador-incoterms/)**

![Comparador de Incoterms](https://raw.githubusercontent.com/HimiDesenlace/comparador-incoterms/main/docs/demo.gif)

**React · TypeScript** · dados tipados conferidos por testes · 44 testes · 5 E2E

#### Base comum

##### [kit-ui-portfolio](https://github.com/HimiDesenlace/kit-ui-portfolio)

Pacote com a interface que os apps compartilham: tema claro e escuro, barra, atalhos, tour, modo simplificado/completo, passagem de dados entre apps e painel PTAX. Versionado por tag (v1.0.0).

[código](https://github.com/HimiDesenlace/kit-ui-portfolio)

**React · TypeScript** · 32 testes · 4 ADRs

### Como estou estudando

Pratico a mesma base em todos os projetos, para a stack ficar consistente:

**TypeScript** · **React** · **Node.js** (Express) · **SQLite / SQL** · Vitest · Playwright · Docker · Git e GitHub Actions

No trabalho, também uso HubSpot, RD Station, Salesforce, WhatsApp Business, Lovable e ChatGPT. Os agentes que opero por lá automatizam prospecção, follow-up, qualificação e atualização de CRM. É daí que vem o interesse em transformar processo comercial em software.

Próximos estudos que os próprios projetos pedem: testes de componente no frontend, autenticação (Supabase é a opção que estudo para salvar dados numa conta) e o Incoterm escolhido ajustando o checklist.

### Formação e trabalho

- 🎓 Comércio Exterior, UNISANTA (2º semestre, previsão 2028)
- 💼 SDR / Consultor de importação na China Link Trading, desde setembro de 2026
- 💻 Estudante de programação, com projetos próprios ligados a vendas e importação

### Idiomas

Português (nativo) · Inglês (avançado) · Espanhol (básico)

### Contato

📧 [Hllpsn@gmail.com](mailto:Hllpsn@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/higor-gon%C3%A7alves-4828b6280/)
