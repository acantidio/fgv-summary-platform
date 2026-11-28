---
title: Gestão de Processos (BPM)
slug: gestao-de-processos
description: Gestão DE e POR processos, cadeia de valor e tipologia de processos, ciclo de vida BPM (CBOK), modelagem AS-IS/TO-BE com BPMN, ferramentas de análise e melhoria (MASP/PDCA, GUT, Ishikawa, 5W2H, FMEA) e indicadores de desempenho.
status: complete
color: teal
---

> [!SUMMARY]
> Processo é um conjunto de atividades que, a partir de **entradas** de um fornecedor, **agrega valor** e entrega uma **saída** a um cliente. A disciplina vai do porquê (visão sistêmica, gestão **DE** x **POR** processos, cadeia de valor) ao como: mapear o **AS-IS** com BPMN e raias, analisar e priorizar problemas e causas (GUT, Ishikawa, 5 Porquês), desenhar o **TO-BE**, planejar a mudança (5W2H, FMEA) e medir com **KPIs** num ciclo PDCA contínuo. Na prova, uma das questões pede para **aplicar essas técnicas a um processo real da sua empresa**.

Prof. Frederico Steiner · 24 h-aula · **A1 (prova) peso 7 + A2 (participação e trabalhos em sala) peso 3** · Nota Final = (A1 × 0,7) + (A2 × 0,3)

---

# 1. A prova — o que o professor destacou

> [!EXAM]
> **Questão anunciada pelo professor:** "Descreva um processo que poderia ser melhorado na empresa e como propõe essa melhoria — como aplicaria as técnicas nesse seu contexto." Não basta citar ferramentas: é preciso **encadeá-las** num roteiro (mapear → identificar → priorizar → causas → soluções → plano → medir) aplicado a um processo concreto.

> [!EXAM]
> **Vídeo do professor sobre a avaliação (WhatsApp, 17/10/2026):**
> - A questão: um processo que poderia ser **efetivamente melhorado dentro da sua empresa** — como você **faria e proporia** a melhoria, descrevendo o **processo de melhoria contínua** e **como aplicaria as técnicas do curso** nesse contexto.
> - A prova é **escrita (dissertativa)** e é "basicamente uma **checagem do seu aprendizado**" — mostre domínio das técnicas aplicadas, não só definições.
> - **Prova = 70%**; os **exercícios feitos em sala** valem o restante (30%).
>
> Transcrição automática de 52 s; o vídeo começa no meio da frase e a leitura acima interpreta trechos com erro de reconhecimento.

## Roteiro-modelo para a questão aplicada

A sequência abaixo é a do próprio material (apostila 2.3.5–2.3.6: "Processo → Problema → Causa → Solução"), organizada em PDCA. Use-a como esqueleto da resposta.

| # | Etapa | Pergunta que responde | Ferramentas do curso | Fase PDCA |
|---|---|---|---|---|
| 0 | Escolher e justificar o processo | Por que este processo importa para a estratégia/cliente? | Cadeia de valor (primário/apoio/controle), alinhamento estratégico | P |
| 1 | Conhecer o processo (**AS-IS**) | Como ele é hoje, quem faz, onde quebra? | SIPOC, 5W1H, fluxograma/**BPMN com raias**, KPIs atuais, benchmarking | C |
| 2 | Identificar problemas | O que dá errado / o que irrita o cliente? | Indicadores, entrevistas, inspeção, brainstorming/brainwriting | C |
| 3 | Priorizar problemas | Qual atacar primeiro? | **Matriz GUT**, Pareto, folha de verificação | C |
| 4 | Identificar causas | Por que o problema acontece? | **Ishikawa (6M)**, **5 Porquês** | C |
| 5 | Priorizar causas | Quais causas pesam mais? | Pareto, votação, grupo nominal | C |
| 6 | Identificar soluções | O que elimina a causa raiz? | Brainstorming, benchmarking, **TO-BE** (handoffs eliminados, automação) | A/P |
| 7 | Priorizar soluções | Qual solução implantar primeiro? | **Matriz BASICO** | A/P |
| 8 | Planejar a implantação | Quem faz o quê, quando, quanto custa? | **5W2H**, piloto, gestão da mudança | P |
| 9 | Prevenir problemas potenciais | O que pode dar errado na implantação? | **FMEA** / brainstorming invertido / plano de contingência | P |
| 10 | Executar e medir | Funcionou? | Piloto, treinamento, **KPIs** (tempo, custo, capacidade, qualidade), metas | D/C |
| 11 | Padronizar e melhorar continuamente | Como não voltar ao que era? | **POP**, governança (dono do processo), novo ciclo PDCA | A |

> [!KEY]
> **Fórmula de resposta em 6 parágrafos** (Complemento — sugestão de estrutura): (1) contexto da empresa e do processo escolhido, com o tipo (primário/apoio/controle) e por que é crítico; (2) AS-IS: como funciona, raias/handoffs e o problema medido (KPI atual); (3) priorização e causa raiz (GUT + Ishikawa/5 Porquês); (4) TO-BE: o que muda no fluxo e por quê; (5) plano de ação 5W2H + riscos (FMEA) + piloto; (6) KPIs e metas, padronização (POP), dono do processo e ciclo PDCA.

## Exemplo resolvido — Unigex / ERP Webgex

> Complemento — exemplo ilustrativo construído para treinar a questão aplicada, não é gabarito oficial. Os números são hipotéticos; substitua pelos dados reais da operação.

**Processo escolhido:** Implantação de novos clientes do ERP Webgex (do contrato assinado ao cliente operando). É um **processo primário** (o cliente percebe diretamente) e **interfuncional**: passa por Comercial → Implantação/Projetos → Suporte → Financeiro.

**AS-IS (raias):** Comercial fecha o contrato e repassa por e-mail/WhatsApp → Implantação agenda kick-off → levantamento de dados (cadastros, fiscal) → parametrização → treinamento → virada → Suporte assume. Handoffs críticos: **Comercial → Implantação** (escopo vendido nem sempre documentado) e **Implantação → Suporte** (cliente chega ao suporte sem histórico).

**Problemas levantados (brainstorming com a equipe) e priorização GUT:**

| Problema | G | U | T | G×U×T | Prioridade |
|---|---|---|---|---|---|
| Lead time de implantação acima do prometido | 5 | 4 | 4 | 80 | 1 |
| Retrabalho de parametrização fiscal | 4 | 4 | 3 | 48 | 2 |
| Chamados de suporte nos primeiros 30 dias | 3 | 3 | 4 | 36 | 3 |

**Causa raiz (Ishikawa + 5 Porquês) do lead time:** Método — não há checklist padrão de dados de entrada; Mão de obra — implantador acumula projetos; Medição — ninguém mede o tempo por etapa; Materiais — cliente entrega planilhas fora do padrão. 5 Porquês: atraso → espera por dados do cliente → cliente não sabe o que enviar → não recebeu checklist no fechamento → o handoff Comercial → Implantação não tem padrão.

**TO-BE:** handoff formal no ERP/CRM (ficha de passagem com escopo, módulos, prazos); checklist de dados enviado no dia da assinatura; kick-off em até 3 dias úteis; marco de "aceite de virada" com transferência registrada para o Suporte.

**Plano de ação (5W2H, uma linha):** *What* implantar ficha de passagem padrão; *Why* reduzir espera por dados (causa raiz); *Who* Gestor de Operações + Diretor Comercial; *Where* fluxo Comercial → Implantação; *When* piloto em 30 dias com 5 novos clientes; *How* modelo no sistema + treinamento do time comercial; *How much* horas internas, sem custo de licença.

**Risco (FMEA):** time comercial não preencher a ficha (probabilidade alta, impacto alto, detecção média) → ação: implantação só agenda kick-off com ficha completa (controle embutido no processo).

**KPIs:** lead time de implantação (dias, contrato → virada); % de implantações no prazo; nº de chamados nos primeiros 30 dias por cliente; retrabalhos de parametrização. Meta exemplo: lead time −30% em 6 meses. **Padronização:** POP de implantação + dono do processo definido (Gestor de Operações) + revisão mensal (PDCA).

> [!EXAM]
> O que o professor valoriza (pelos critérios do material): **visão ponta a ponta** (handoffs entre áreas), atacar a **causa** e não o sintoma ("um dos graves erros… é tentar resolver o problema e não atuar nas causas"), **indicadores** antes x depois (AS-IS x TO-BE) e **pessoas** — treinamento, piloto e gestão da mudança.

---

# 2. Atividades em sala

## Exercício central — Fábrica de Bolos da Vovó GV

Estudo de caso do Prof. Steiner, conduzido como **simulação** (sala de aula invertida): o professor interpreta o CEO **Sr. Bernardo Apetite** ("não é uma pessoa fácil") e os grupos competem para conquistar o projeto.

**O caso:** rede fundada em 2010 a partir da receita de bolo de morango da avó; fatura mais de $500 milhões; **300+ lojas** (50 próprias no RJ + 250 franqueadas). Lojas de no mínimo 90 m² (30 m² atendimento/delivery, resto produção). Franqueados compram insumos de fornecedores locais **homologados** por Operações Comerciais; lojas próprias pedem à matriz (estoque central em São Cristóvão). Cinco linhas de produto (Tradicional, Gourmet, Recheado/Piscina, Cupcakes, Bolo de Copo), 100+ sabores. Empresa familiar em profissionalização. Na convenção, franqueados reclamaram dos processos → plano de criar **manual de processos** e adotar o ERP **BOLOSYSTEM** (todas as transações devem ser registradas).

**Entregas pedidas:**
1. **Carta de apresentação** (~30 linhas) convencendo o CEO da importância da revisão de processos, a partir do diagnóstico.
2. **Mapa da Cadeia de Valor** da franqueadora e relações entre processos e funções.
3. **Modelagem BPMN (ou fluxograma ANSI)** dos processos-chave com foco nos **handoffs Pedido x Produção x Preparação/embalagem para entrega**, considerando a integração com o BOLOSYSTEM.

> [!KEY]
> **Lição do exercício:** o problema não era o produto (o bolo é o "tesouro" da rede) e sim **padronizar um negócio nascido na cozinha da família em 300 lojas sem depender do dono**. Processo bem desenhado = controle embutido no fluxo (ex.: "nenhum bolo produzido sem venda registrada no sistema"), em vez de mais auditoria.

### Entrega do grupo — Carta (não é gabarito oficial)

O grupo (BPMN Solutions) diagnosticou três pontos a partir da conversa com o CEO: **(1) visibilidade** — vendas não lançadas no BOLOSYSTEM = royalty que não chega e decisão no escuro; **(2) insumo** — maior queixa dos franqueados pode virar negócio e controle (quem compra a pré-mistura da rede revela quanto produz); **(3) papéis** — casos difíceis sobem ao CEO; homologação de fornecedores e o sistema sem dono claro. Proposta: começar pelo processo central — **do pedido ao bolo embalado** — formalizando a regra de ouro do CEO (**bolo só vai ao forno após pagamento registrado e ordem de produção**). Saídas: manual de processos em linguagem de loja, indicadores via sistema, definição de responsáveis por etapa, base de dados para decidir a fábrica de pré-mistura; piloto em uma loja própria e uma franqueada de rua.

### Entrega do grupo — Cadeia de Valor (não é gabarito oficial)

| Coluna | Conteúdo |
|---|---|
| Fornecedores | Matéria-prima (farinha, ovos, fermento, leite), embalagens, equipamentos (fornos) |
| Insumos | Matéria-prima homologada, embalagens, equipamentos, mão de obra, receitas e novos sabores |
| **Primários** | Atender pedido/produzir/embalar → transferir padrão ao franqueado → dar suporte ao franqueado → vender e implantar novas franquias |
| **Apoio** | P&D de receitas, homologar fornecedores e compras, comprar e distribuir insumos, gerir BOLOSYSTEM/marketing/finanças, gerir pontos comerciais e pessoas |
| **Controle** | Monitorar desempenho, auditar lojas, gerir contratos e regras de franquia, conformidade sanitária, planejar estratégia e sucessão |
| Outputs | Bolos, direito de uso da marca e know-how, fichas técnicas e manual, suporte operacional, insumos distribuídos, campanhas |
| Mercado receptor | Franqueados (~90 proprietários de 250 lojas) e lojas próprias (50, RJ) |
| Mercado consumidor | Consumidor final: famílias (festas), escritórios (pedidos à tarde), público de "loja de bairro" |

### Entrega do grupo — BPMN (não é gabarito oficial)

Pools **Cliente**, **BOLOSYSTEM** e **Loja da rede** (raias Atendimento · Produção/cozinha · Embalagem e entrega). Fluxo: *Pedido recebido* (evento de início de mensagem: balcão, telefone, WhatsApp, site, iFood) → Receber pagamento → **gateway exclusivo** "Pagamento confirmado?" (não → fim "Pedido não concluído") → Registrar pagamento no BOLOSYSTEM → gateway "Há bolo pronto?" (sim → embalagem; não → Gerar ordem de produção) → cozinha: consultar ficha técnica → separar ingredientes → preparar massa → assar → **evento intermediário de tempo** "Tempo de descanso cumprido" → Embalar para viagem → gateway "Forma de retirada?" (retirada imediata; encomenda → evento de mensagem "Cliente chegou"; entrega → Despachar → fim "Bolo despachado") → Entregar no balcão → fim "Bolo retirado".

> [!EXAM]
> Saiba **ler** um BPMN: pool x raia, tarefa, gateway exclusivo (X) x paralelo (+), evento de início/intermediário/fim, fluxo de sequência (linha cheia, dentro do pool) x **fluxo de mensagem** (tracejado, entre pools). Os handoffs aparecem onde o fluxo **cruza raias**.

## Exercício — Mapeamento da Cadeia de Valor e Tipologia de Processos (entrevista em grupo, 50 min)

Template do professor: **Principais Fornecedores → Principais Insumos → Processos (Primários · Apoio · Controle) → Principais Produtos/Outputs → Mercado Receptor → Mercado Consumidor.** Exemplo preenchido do professor — **Fábrica de Madeira Reciclada**:
- Fornecedores: cooperativas de reciclagem e catadores, demolidoras e empresas de reforma, fornecedores de ferragens/tintas/vernizes ecológicos, transportadoras, equipamentos industriais.
- Insumos: madeira reciclada (paletes, móveis usados, sobras de obra), ferragens, tintas e vernizes à base d'água, cola ecológica, embalagens sustentáveis, mão de obra, máquinas.
- Primários: Captação/Compras, Logística operacional, Engenharia de produto/Design, Produção, Expedição e entrega, Vendas/Comercial.
- Apoio: Compras e suprimentos, Manutenção, RH, Marketing e comunicação, P&D, Adm/Financeiro, SAC.
- Controle: SGI/ESG, Auditoria, Licenças, Compliance.
- Outputs: móveis de madeira reciclada, peças de decoração sustentáveis, projetos sob medida.
- Mercado receptor: lojas de móveis e decoração, arquitetos e designers, lojas colaborativas e feiras. Mercado consumidor: consumidores conscientes, jovens e famílias (estilo rústico), empresas com foco ESG, hotéis e restaurantes eco-friendly.

> [!KEY]
> **Mercado receptor x consumidor:** receptor é quem recebe o output para revender/especificar (canal: lojista, franqueado, arquiteto); consumidor é quem usa o produto final.

A dinâmica parte das perguntas do **Perfil do Negócio (após Rummler & Brache — *Improving Performance*)**: 1) Quais valores nortearão nosso negócio? 2) Qual é o nosso propósito? 3) Quais considerações sobre o ambiente externo suportarão nossa estratégia? 4) O que oferecer ao mercado? 5) Quais os critérios de avaliação de oportunidades? 6) Quais mercados servir? 7) Como capturar novas oportunidades? 8) Quais fatores importam para o cliente na decisão de compra? 9) Quais fatores representarão minha vantagem competitiva? 10) **Quais são os macroprocessos da minha empresa e como se relacionam na transformação do meu produto?**

## Outras dinâmicas e casos de aula

- **Aeroporto da "Grande Cidade":** tempo médio de entrega de malas de **25 min** após o desembarque; como reduzir a espera? (Reflexão: às vezes o melhor redesenho atua na **percepção do cliente** — ex.: alongar o trajeto do passageiro até a esteira — e não só no processo interno. Complemento: caso clássico de gestão de filas.)
- **Debate (15 min):** "Qual a próxima onda e qual a interface DE processos com ela?" — ondas de Alvin Toffler (1ª agrícola, 2ª industrial, 3ª tecnologia e conhecimento, 4ª?). Megatendências (IA, automação, economia da experiência, ESG, trabalho assíncrono…).
- **Reflexões:** descreva problemas do dia a dia que incomodam — frequência (alta/média/baixa), impacto técnico, comercial e financeiro, "pequenos problemas, grandes dores de cabeça".
- **Exercício Central de Cursos aos Estudantes (20 min):** modelagem de processo de atendimento.
- **Prosumers e autosserviço:** self check-out, Whole Foods — o cliente executa parte do processo (Toffler: produtor + consumidor).
- **Filme:** *Indústria Americana* (Netflix, *American Factory*) — choque de culturas de processo.
- **Exemplo PSP (blitz policial):** PLAN (problema: blitz mal realizadas; causas: falta de treinamento, de planejamento e população desinformada; metas: 100% dos agentes treinados) → DO (treinamento, checklists/protocolos, comunicação pública, blitz piloto) → CHECK (% policiais treinados, % blitz conforme protocolo, redução de reclamações, pesquisa de percepção) → ACT (ajustar treinamento, consolidar boas práticas como padrão).
- **Ishikawa — Rede XYZ de TV perdendo audiência:** causas em Modelo de Negócios, Programação, Mídias alternativas (web, celular, games, TV a cabo), Pessoas (perda de profissionais front/back stage, encarreiramento lento), Concorrência, Qualidade do sinal/capilaridade de antenas.

---

# 3. Fundamentos

## Definições de processo

> [!KEY]
> **Processo** — "Conjunto de atividades lógicas, relacionadas e sequenciais que, a partir de uma **entrada** de um fornecedor, **agrega-lhe valor** e produz uma **saída** para um cliente" (Rummler & Brache, *Improving Performance*). Também: "sequências de atividades que transformam insumos em produtos, sejam bens ou serviços" (Hammer & Champy, *Reengineering the Corporation*); "atividades previamente estabelecidas cujo objetivo é determinar como o trabalho será realizado" (*Fundamentals of BPM*). Pelo CBOK: conjunto de atividades executadas para alcançar uma ou mais metas, por **pessoas e máquinas**; pode terminar ou **transferir o controle** a outro processo.

**Abordagem por processos:** Fornecedor → fornece entrada (Inputs) → Processador executa o processo (Propósito + **Governança**) → Cliente recebe a saída ("Valor"). Exemplos do slide: doença → tratamento (hospital) → cura; vaca → fábrica → leite.

> [!KEY]
> **BPM (Business Process Management)** — abordagem estratégica e tática; metodologia para **identificar, desenhar, executar, documentar, medir, monitorar e controlar** processos de negócio, automatizados ou não, alinhados aos objetivos estratégicos (BPM CBOK v4, ABPMP).

## Histórico (linha do tempo do professor)

- **1516** — Empirismo e racionalismo (Bacon, Descartes).
- **1760–1860** — Divisão do trabalho (James Watt, Adam Smith): força física, trabalho artesanal.
- **1890–1929** — Organização e eficiência: Administração Científica (Taylor e Ford), Teoria Clássica (Fayol), Burocracia (Weber): padronização, operar máquinas.
- **1930–1960** — Foco no humano: Relações Humanas (Elton Mayo), Comportamental (McGregor, Maslow, Herzberg), Sistemas abertos/Estruturalista/Neoclássica, **Toyotismo (Taiichi Ohno, 1954)**, Sistemas sociotécnicos.
- **1959–1980** — Inovação e flexibilidade: Schumpeter, Desenvolvimento organizacional (Bennis, Schein), Aprendizagem organizacional (Senge), Contingência (Lawrence e Lorsch), Administração flexível (Toffler).
- **Século XXI** — Gestão moderna: Lean, Six Sigma, SGI; PMO, BPM, BSC; Reengenharia, On Demand; Métodos ágeis; OKRs; CRM; ICP, Persona; BANT, MEDDIC, funil TOFU/MOFU/BOFU, SPIN Selling. Competências: inovar, reinventar, aprender, liderar mudanças, gerir conhecimento, velocidade, experiência.

A apostila destaca a evolução: controle estatístico de processos, Kaizen, gestão da qualidade, reengenharia, sistemas de gestão integrados, Seis Sigma, Lean, Agile e BPM. Indústria 1.0 (vapor, tear mecânico 1784) → 2.0 (energia elétrica, linha de montagem 1870) → 3.0 (eletrônica/TI, primeiro CLP Modicon 084, 1969) → 4.0 (sistemas ciberfísicos, máquina fala com máquina, ML).

> "Sem processos… nada será possível." — slide do professor

## Por que BPM agrega valor (7 razões)

1. **Visão sistêmica** — enxergar a empresa como processos interligados; eliminar **silos** departamentais.
2. **Eficiência operacional** — identificar gargalos, retrabalho e desperdícios.
3. **Melhoria contínua** — ciclos PDCA e Six Sigma; processos gerenciáveis.
4. **Foco no cliente** — processos desenhados com orientação ao cliente; satisfação, fidelização e vantagem competitiva.
5. **Agilidade e inovação** — adaptação mais rápida ao mercado; digitalização e automação.
6. **Governança e conformidade** — padrões, responsabilidades e fluxos claros; conformidade regulatória (ISO, LGPD).
7. **Apoio à estratégia** — alinha processos aos objetivos e permite medir performance (KPIs de processos).

## Trilogia-chave: Pessoas, Processos e Tecnologia

Partes **interdependentes**: mudança em uma afeta as outras; ações isoladas precisam de objetivo comum; a soma gera sinergia. As pessoas precisam conhecer os processos para executá-los e melhorá-los e escolher a tecnologia que os suporta. No slide, somam-se as culturas **Digital**, de **Customer Success** e de **Inovação**.

## Modelos de maturidade de processos

Não há modelo único; a base é o **CMM/CMMI** (Capability Maturity Model, originalmente para desenvolvimento de software).

| Nível CMMI | Nome | Característica |
|---|---|---|
| 1 | Inicial | Práticas caóticas — processos imprevisíveis, reativos, pobremente controlados |
| 2 | Gerenciado | Práticas repetidas — processos planejados, executados, medidos e controlados |
| 3 | Definido | Práticas baseadas em competências — processos descritos em padrões, ferramentas e métodos |
| 4 | Previsível (Quantitativamente gerenciado) | Práticas mensuradas — controle estatístico/quantitativo |
| 5 | Otimizado | Melhoria contínua baseada em compreensão quantitativa das causas da variação |

Outros modelos: **BPMM** (Business Process Maturity Model — processos de negócio: Inicial, Gerenciado, Definido/Modelado ponta a ponta, Quantitativamente gerenciado/Previsível, Em otimização/Inovador), **PCMM** (People CMM — gestão de pessoas: Inicial → Gerenciado → Definido → Previsível → Otimizado/inovação contínua em talentos), **OTM** (transformação organizacional), **COBIT** (governança de TI: 0 Inexistente, 1 Inicial/Ad hoc, 2 Repetível, 3 Definido, 4 Gerenciado e mensurado, 5 Otimizado).

> [!EXAM]
> Maturidade de processos = grau de desenvolvimento e excelência dos processos. Quanto mais madura, mais **estruturados, previsíveis e eficientes**. O COBIT começa no nível **0 (inexistente)**; o CMMI começa no **1 (inicial)**.

---

# 4. Visão sistêmica

> [!KEY]
> **Toda empresa é um sistema** — conjunto de elementos interdependentes formando um todo organizado (do grego: "combinar, ajustar, formar um conjunto"). A **visão sistêmica** vai além da holística (entender o todo): inclui as **interações permanentes, mutantes e evolutivas** com o ambiente (Capra).

## Hierarquia de processos (5 níveis)

1. **Sistema** — a empresa como um todo (coordena macroprocessos).
2. **Funções** — grandes áreas (MKT, Finanças, Produção, RH).
3. **Processos** — geram entregas de valor específicas (Contas a Receber, Contas a Pagar, Tesouraria, Fiscal, Controladoria).
4. **Atividades** — agrupam operações dentro do processo (Conciliação, Avaliação de fornecedores, Pagamentos).
5. **Tarefas** — execução prática operacional (Cadastrar fornecedor, Inputar nota no sistema, Classificar fornecedores).

Apostila (CBOK): Macroprocesso/Função → Processo → Subprocesso (entradas e saídas num único departamento) → Atividades → **Procedimentos** (tarefas com rotina e prazo) → Tarefas (acionamentos, inclusões, alterações, exclusões, consultas).

> [!KEY]
> **Cargo x Função x Processo de trabalho:** **cargo** é a posição no organograma (e na legislação trabalhista); **função** é o conjunto de processos e entregas pelos quais uma pessoa ou departamento responde; **processo de trabalho** é o conjunto de atividades e tarefas sob responsabilidade de um profissional.

## Tipologia de processos

| Tipo | O que é |
|---|---|
| **Primários** (essenciais/finalísticos) | Interfuncionais, ponta a ponta, **agregam valor diretamente para o cliente** |
| **Apoio / Suporte** | Suportam os primários (e outros de apoio ou gestão); entregam valor a **outros processos** |
| **Controle / Gestão** | **Medem, monitoram, controlam** e administram o presente e o futuro do negócio; asseguram operação conforme objetivos e metas |

> [!EXAM]
> A organização deve **segmentar processos primários, de apoio e de controle** (princípio do CBOK v4). É exatamente a estrutura do template de Cadeia de Valor usado em aula.

## Handoffs e rupturas

> [!KEY]
> **Handoff** — transferência de responsabilidade sobre uma tarefa, processo ou informação de uma pessoa ou área para outra. É onde os processos mais **quebram**.

Causas comuns de rupturas: falta ou erro de informação; **handoffs mal feitos** (transferência incompleta); sistemas que não se integram; mudança de prioridades sem comunicação; falta de materiais/insumos; ninguém sabe "de quem é" o próximo passo; barreiras entre departamentos.

**Análises e mudanças de processo devem contemplar:** objetivos não alcançados, falhas nas interações com o mercado, **handoffs que criam desconexões entre funções**, gargalos, medições de desempenho, integração de sistemas.

**Cadeia expandida (visão holística e sistêmica):** fornecedor do fornecedor → fornecedor → empresa → cliente → cliente do cliente, com fluxo de produto e R$, comunicação (MKT) e feedback (voz do mercado), sob o macroambiente e a concorrência (rivalidade, entrantes, substitutos). "**Valor e Tempo** estão presentes em todas as etapas."

**Lacuna entre discurso e prática:** a adesão à estratégia cai da Diretoria ao Colaborador ao longo do tempo — lacuna de relacionamento operação x estratégia, comunicação e sintonia.

## Gestão DE processos x Gestão POR processos

| | **Gestão DE processos** | **Gestão POR processos** |
|---|---|---|
| Definição | Abordagem sistemática orientada ao **mapeamento, redesenho e melhoria de UM processo** | Metodologia de **gerenciar a organização inteira a partir dos seus processos** de negócio |
| Foco | Eficiência | Eficiência **e** eficácia |
| Ênfase | Tarefa, procedimento, instrução de trabalho | O "todo" |
| Lógica | "Os meios justificam os fins" (facilitadores são o foco) | "Os fins justificam os meios" (o cliente é a figura decisiva) |
| Cliente | Menor relevância | Maior relevância |
| Exigência | — | Visão ampla do cliente e do mercado; **extinção de feudos**; arquiteturas bem definidas |
| Ferramentas (slides) | PDCA, Seis Sigma | Lean: SMED, suavização da demanda, sistema puxado, manufatura celular, Jidoka, one piece flow, Kanban |
| Nível | Operacional/tático ("melhoria da rotina") | Estratégico ("para a competitividade") |

**Propósitos da Gestão DE:** entender, melhorar e padronizar um processo (As-is x To-be x Should-be x Must-be); análises focadas; aumentar eficiência e eficácia; monitorar e controlar.
**Propósitos da Gestão POR (Elo Group):** melhorar a interface entre áreas; estrutura de coordenação e controle por processo com **responsabilidade e prestação de contas**; orientar sistemas de informação, documentação normativa, competências dos colaboradores e **alocação de recursos/orçamento** a partir dos processos.

> [!EXAM]
> Diferença clássica de prova: **DE** = gerenciar processos existentes (mapeados, monitorados, sob controle); **POR** = filosofia de gestão da organização inteira pelo inter-relacionamento das áreas, com foco no cliente. Empresas "departamentalizadas" dificilmente implantam a gestão POR por completo — exigiria equipes multifuncionais com um único gestor responsável pelo fluxo inteiro.

**Exemplos de ferramentas de gestão POR processos (Lean):** SMED (troca rápida de ferramenta/set-up), suavização da demanda (previsibilidade), sistema puxado (demanda real, just in time), manufatura celular (times autodirigidos), **Jidoka** ("automação com toque humano"), one piece flow, **Kanban** (acompanhamento do processo etapa a etapa).

## Papéis no gerenciamento de processos

- **Dono do processo (owner)** — garante que o processo atenda às expectativas de desempenho (eficácia e eficiência); assegura que seja projetado, implementado, monitorado e controlado.
- **Líder/Patrocinador (sponsor)** — executivo; define visão e estratégia de BPM, alinha objetivos de desempenho à estratégia; **não se envolve operacionalmente**.
- **Controlador (steward)** — alinha procedimentos operacionais aos requisitos corporativos; feedback ao dono.
- **Analista de processos** — especialista ponta a ponta; diagnostica, analisa, prioriza mudanças.
- **Regulador/Controller** — conformidade com melhores práticas, leis, normas; audita.

Definir **quem executa, quem é o dono e quem é o cliente** evita: rupturas (handoffs), "penumbras" e guerra fria de poder entre áreas, falhas de comunicação, insatisfação de clientes, acidentes de trabalho.

---

# 5. Ciclo de vida BPM (CBOK)

> [!KEY]
> **Strategy Execution — BPM Life Cycle (ABPMP):** 01 **Alinhamento à estratégia e metas** → 02 **Arquitetar mudanças** → 03 **Desenvolver iniciativas** → 04 **Implementar mudanças** → 05 **Medir o sucesso**, sustentado por competências organizacionais (governança de processos, gestão de projetos/mudança/comunicação, gestão de performance, arquitetura, análise e design de processos, qualidade, centros de excelência, gestão da mudança organizacional, de TI e do conhecimento).

1. **Alinhamento de estratégias e metas** — entender o grau de agregação de valor do processo para o foco estratégico; definir quais processos precisam mudar; compromisso das partes interessadas; iniciar o plano de melhoria.
2. **Arquitetar mudanças** — AS-IS x TO-BE: modelagem, análise, desenho e medição; priorizar processos e dimensionar recursos.
3. **Desenvolver iniciativas** — decidir sobre o detectado no AS-IS e desenhar o novo processo, com **simulação/prototipagem** e **testes-piloto**; de forma técnica e **humana**. Entregáveis: modelagem em vários níveis, necessidades de dados e integrações, regras de negócio, **estratégia para eliminar handoffs**, métricas esperadas, comparação de cenários, estratégia de automação, plano de implantação.
4. **Implementar mudanças** — sistêmica (com BPMS) ou não sistêmica; plano com: grupo de trabalho, cronograma, **gestão das mudanças**, projeto de implantação, **plano de riscos**, plano de tecnologias, repositório de informações, **plano de medição**.
5. **Medição e controle** — indicadores de eficiência e eficácia; o princípio básico da medição é a **comparação** (AS-IS x TO-BE), sem abandonar requisitos legais e a satisfação do cliente. Dimensões mais usadas: **tempo, custo, capacidade, qualidade**.
6. **Refinamento** (apostila) — melhoria contínua: "voltamos ao início".

> [!EXAM]
> **Contradição entre fontes:** os slides (figura ABPMP) mostram **5 fases** terminando em "Measure Success"; a apostila descreve **6 fases**, acrescentando o **Refinamento do processo**. Siga os slides (5 fases) e mencione que o ciclo recomeça (refinamento/melhoria contínua).

**Princípios de BPM (CBOK v4):** mudança de processos é disciplina de gestão orientada ao negócio; deve envolver as partes interessadas e seus requisitos; abordada **de fora para dentro (outside-in)**, orientada ao cliente e ao resultado; processos geridos de forma **sistêmica**; toda mudança alinhada à estratégia e ao plano operacional (com métricas); segmentar primários, apoio e controle; mudanças afetam **pessoas, sistemas e processos**; gestão contínua num modelo de **ciclo de vida**.

**Recuperação de serviço (ACSI):** retenção de clientes — **84%** sem problema, **92%** com problema resolvido eficazmente, **46%** com problema não resolvido. Resolver bem um problema fideliza mais do que não ter problema.

**MEG (FNQ, 2017):** considerando desenvolvimento sustentável e compromisso com as partes interessadas, a **liderança transformadora**, a partir do **pensamento sistêmico**, define estratégias implementadas por meio da **orientação por processos** e com **adaptabilidade**, gerando **valor**; a organização evolui por **aprendizado organizacional e inovação**. **Ciclo PDCL** (Plan, Do, Check, **Learn**): definição dos processos e padrões → planejar/executar/verificar (comparar com o padrão)/aprender → analisar de forma integrada → aprender.

---

# 6. Modelagem: AS-IS, TO-BE e notações

> [!KEY]
> **AS-IS** — mapeamento do processo **como é executado hoje** (análise documental, desenho, fatores de desempenho, constatações/riscos/impactos). **TO-BE** — redesenho: como deverá ser executado no futuro, com mais valor ao cliente, menos custo e tempo de ciclo (eliminar atividades improdutivas) e melhor qualidade (menos fragmentação). Todo modelo é uma **representação parcial** da realidade.

**As is x To be x Should be x Must be (Progressiva Consultoria):** do processo atual, conforme a **amplitude da mudança**: **baixa → To Be** (melhoria incremental), **alta → Should Be** (redesenho ideal); ambos levam ao **Novo Processo** e ao **Must Be** (o que obrigatoriamente precisa ser), num ciclo contínuo guiado por **Valor e Tempo**.

**Onde buscar melhorias no AS-IS:** atividades repetitivas, lead time elevado, atividades manuais, **excesso de aprovações**, responsáveis incorretos, interfaces com outros processos; depois, análise SWOT do ambiente. As melhorias devem respeitar normas e regulamentações.

## Metodologias de representação

| Notação | Descrição |
|---|---|
| **BPMN** (Business Process Model and Notation) | Padrão do **OMG**; apresenta o modelo para públicos diferentes |
| **Fluxograma** | Padrão **ANSI** (1970); conjunto simples de símbolos (início/fim, atividade, decisão, conector, fluxo); entendimento rápido |
| **EPC** (Event-driven Process Chain) | Da estrutura **ARIS**; fluxo **evento → função → evento**; operadores lógicos E, OU, OU exclusivo ("regras") |
| **UML** (Unified Modeling Language) | Mantido pelo **OMG**; diagramas para requisitos de sistemas de informação (estruturas: classes, componentes, objetos…; comportamentos: atividades, casos de uso, sequência…) |
| **IDEF** (Integrated Definition Language) | Padrão **FIPS** (desenvolvido pela Força Aérea dos EUA); entradas, saídas, mecanismos, controles e níveis de detalhe |
| **Value Stream Mapping** | Do **Lean**; mostra eficiência pelo uso de recursos e tempo |

> [!EXAM]
> Associe a notação à origem: **BPMN e UML → OMG**; **Fluxograma → ANSI**; **EPC → ARIS**; **IDEF → FIPS/Força Aérea dos EUA**; **VSM → Lean Manufacturing**.

## BPMN 2.0 — símbolos essenciais

- **Conectores:** fluxo de **sequência** (seta cheia, ordem das atividades); fluxo de **mensagem** (tracejado, entre pools); **associação** (pontilhado, artefatos).
- **Atividades:** tarefa (simples), de serviço, de envio/recebimento de mensagem, manual, de usuário, de script, de regra de negócio.
- **Gateways:** **exclusivo (X)** — o fluxo segue por uma condição; **paralelo (+)** — divide em fluxos simultâneos; **inclusivo (O)** — um ou mais caminhos verdadeiros; complexo (*); baseado em eventos.
- **Eventos:** **início** (simples, mensagem, tempo, condicional, sinal, múltiplo), **intermediários** (escalação, link, tempo, mensagem), **fim**.
- **Pools e raias (swimlanes):** quem executa.

Softwares citados: MS Visio, ARIS, Cawemo, Draw.io, Modelio, **Bizagi**, **HEFLO**, Lucidchart, SmartDraw, até PPT/XLS.

## Swimlane (raias de piscina)

> [!KEY]
> **Raias** (Rummler & Brache) não são uma notação, mas uma construção usada em BPMN, EPC, UML e fluxogramas: cada linha representa um executor (área, papel, sistema, organização externa), tornando visíveis os **handoffs**. Vantagens: colaboração, handoffs explícitos, fluxos de material e mensagens. Desvantagens: complexo quando a responsabilidade é compartilhada; pode **preservar a mentalidade de silo**.

**Regras para um bom fluxo (apostila):** descrever todas as etapas; atividades com **verbo no presente** (recebe, registra, verifica); **um verbo por retângulo**; evitar executores genéricos ("Matriz", "Banco" — especificar área/cargo); identificar documentos e vias (sem ação dentro do símbolo de documento).

## Outras ferramentas de representação

- **Value Stream Map (VSM):** fornecedores → processos (fundição, usinagem, polimento, pintura, montagem) → clientes, com PCP; mede **OCT** (tempo de operação), **C/O** (setup), **OEE** (disponibilidade × produtividade × qualidade), operadores, esperas; **Lead Time** total x **tempo de valor agregado** (ex.: LT = 129 h; VA = 35 h).
- **Mapa de Experiência** (ex.: Comcast "Social Gamer"): jornada do cliente por fases (experiências passadas, awareness, escolha, compra, uso, compartilhamento), motivadores e pontos de contato.
- **Storyboard** (jornada hospitalar pediátrica em 9 passos: consulta/emergência → agendamento → consulta → pré-cirurgia → cirurgia → pós → internação → volta para casa → retorno).
- **Service Blueprint:** evidência física → ações do cliente → *linha de interação* → ações visíveis do funcionário (onstage) → *linha de visibilidade* → ações invisíveis (backstage) → *linha de interação interna* → processos de suporte (ex.: hotel: check-in, levar malas, room service, check-out).
- **Relationship Map / Mapa de Contexto:** funções da empresa e relações cliente-fornecedor entre elas (fornecedores à esquerda, clientes à direita, governo/ambiente acima); revela **rupturas**: relações que existem mas não agregam valor, que não existem mas são necessárias, e que existem mas precisam de ajuste.
- **Modelo de referência / Phase Exit Criteria:** processo de desenvolvimento de produto em fases (Market Vision → Strategy → Define → Design/Integrate → Demonstrate → Deliver and Delight) com critérios de saída por fase.

---

# 7. Melhoria de processos e solução de problemas

> [!KEY]
> Quase todos os métodos de melhoria derivam do **PDCA (ciclo de Deming)**: **P**lan (metas e métodos), **D**o (executar e medir), **C**heck (verificar resultados), **A**ct (agir corretivamente ou padronizar). DMAIC, Kaizen, MASP e MAMP têm o PDCA como base.

**PDCA aplicado (slides):** PLAN — localizar problemas/oportunidades, observar e entender causas, gerar propostas, estabelecer metas e padrões. DO — estruturar o plano de ação (responsáveis, prazos, recursos), implantar piloto. CHECK — verificar resultados x metas, garantia da qualidade. ACT — disseminar em larga escala as melhores práticas, aprimorar continuamente e agir preventivamente para que o problema não volte.

## MASP — PDCA x DMAIC

| Aspecto | **DMAIC** (projetos) | **PDCA** (MASP e MAMP) |
|---|---|---|
| Significado | Define, Measure, Analyze, Improve, Control | Plan, Do, Check, Act |
| Origem | **Seis Sigma** | Gestão da Qualidade Total (TQC) — **W. Edwards Deming** |
| Objetivo | Melhorar processos existentes com foco em **redução de variação e defeitos** | Melhoria contínua de processos, produtos e serviços |
| Quando usar | Problemas **complexos**, diagnóstico profundo e controle estatístico | Melhoria contínua e problemas mais **rotineiros** |
| Foco | Solução estruturada e controle pós-implementação | Solução **iterativa e rápida**, ciclos sucessivos |
| Abordagem | Dados e **análise estatística** | Observação, experimentação e ajustes |
| Complexidade | Mais formal e estruturado | Mais simples e ágil |
| Ferramentas | SIPOC, Causa e Efeito, capabilidade, gráficos de controle | 5W2H, brainstorming, Pareto, checklist |

**MASP — PSP x PMP:** **PSP** (Processo de Solução de Problemas) — para resolver **um problema ou efeito indesejado**; **PMP** (Processo de Melhoria de Processo) — para **melhorar um processo existente**, continuamente. A apostila cita o MASP com **8 etapas** e o **MAMP** (Mauro Márcio F. de Mendonça) com **18 etapas**, ambos sobre o PDCA.

> [!EXAM]
> A análise de processo **começa pelo C (Check)**: conhecer o processo, identificar e priorizar problemas, identificar e priorizar causas. A melhoria (soluções, plano de ação) corresponde ao **A (Act)** — ação corretiva — e ao **P (Plan)** do novo processo. Sequência-mestra: **Processo → Problema → Causa → Solução**.

## Ferramentas por etapa (apostila)

| Etapa | Ferramentas |
|---|---|
| Conhecer o processo | 5W2H/5W1H, **SIPOC**, fluxograma, benchmarking, KPIs |
| Identificar problemas | Análise de indicadores, pesquisas, inspeções, entrevistas, brainstorming |
| Priorizar problemas | Folha de verificação, **Pareto**, **Matriz GUT**, grupo nominal, Matriz BASICO |
| Identificar causas | **5 Porquês**, brainstorming, **diagrama de causa e efeito** |
| Priorizar causas | Grupo nominal, Pareto, votação |
| Identificar soluções | Brainstorming, benchmarking |
| Priorizar soluções | **Matriz BASICO** |
| Planejar | **5W2H** (plano de ação) |
| Problemas potenciais | Brainstorming invertido, plano de contingência, **FMEA** |

> [!KEY]
> **SIPOC** — **S**upplier (fornecedor), **I**nput (entradas), **P**rocess (atividades), **O**utput (saídas), **C**ustomer (clientes). Visão de alto nível do processo antes do fluxo detalhado.

> [!KEY]
> **5W1H x 5W2H** — **5W1H** (What, Why, Who, When, Where, How) serve para **levantar dados/mapear** o processo. **5W2H** acrescenta **How much** (quanto custa) e serve para o **plano de ação**. Os slides usam **5W2H1S** (+ **S**tatus: a realizar, em andamento, concluído). Ação com verbo no infinitivo; "When" com datas (nunca "imediatamente" ou "em curto prazo").

## Geração de ideias

- **Brainstorming** — geração rápida e criativa de ideias; **estruturado** (cada um por rodada, pode "passar") ou **não estruturado** (espontâneo, risco de dominação). Regras: neutralidade (não criticar, julgar ou elogiar), registro visível, fidelidade às palavras, igualdade. Grupo de **5 a 12 pessoas**, sessão de **5 a 15 minutos**; quantidade importa.
- **Brainwriting** — ideias escritas: evita intimidação dos tímidos e dominação dos extrovertidos, gera mais ideias em menos tempo. **6-3-5**: 6 pessoas, 3 ideias cada, 5 minutos por rodada. **Brainwriting Pool**: ideias numa pilha central. Ferramentas: Miro, Mural, Lucidspark, Canva Whiteboards etc.
- **Brainstorming invertido** (negative brainstorming) — gera ideias contrárias para identificar **problemas potenciais**.

## Ferramentas estatísticas e de análise

- **Histograma** — distribuição da variação dos dados de um processo. Formas: normal, assimétrica, bimodal, platô, pente, truncada, pico lateral.
- **Diagrama de dispersão** — pares de dados para verificar **correlação** (positiva, negativa, nenhuma). Ex. de aula: investimento em propaganda x vendas.
- **Gráfico de controle** — verifica se o processo está **dentro dos limites estatísticos** de controle.
- **Diagrama de Pareto** — regra **80/20**: 20% das causas concentram 80% dos problemas; **quantitativo**, prioriza problemas ou causas.
- **Diagrama de causa e efeito (Ishikawa / espinha de peixe)** — foca nas **causas** e não nos sintomas; problema na cabeça, causas principais nas espinhas; use os "porquês".

> [!EXAM]
> **6M x 7M — contradição entre fontes.** Slide: **6M = Mão de obra, Materiais, Meio ambiente, Métodos, Máquinas, Medições**. Apostila: **7M = Material, Money (dinheiro), Method, Machine, Management (gestão), Man, + Meio ambiente** (sem "Medição"). Siga o slide (6M com Medições) e saiba que as famílias são sugestões — podem ser criadas outras.

> [!KEY]
> **5 Porquês** — decompor a causa sucessivamente até a **causa raiz**. Exemplo da apostila: fila longa → poucos caixas → demissão sem reposição → política de contenção de despesas.

## Matriz GUT

> [!KEY]
> **GUT** — prioriza **problemas** (qualitativa). **G**ravidade (impacto se não resolvido), **U**rgência (tempo até agravar), **T**endência (potencial de piorar). Notas de 5 a 1 (podem repetir); prioridade = **G × U × T** (máximo **125**). Desempate: G, depois U, depois T; persistindo, consenso.

**Derivação dos slides — GUTFI:** acrescenta **F**requência e **I**mpacto estratégico/financeiro; prioridade = G×U×T×F×I (máximo 3.125). Exemplo de aula (evento): atraso na montagem dos palcos 5·5·5·5·5 = **3.125 (1º)**; falha no credenciamento 5·5·4·4·5 = **2.000 (2º)**; abastecimento de alimentos 4·4·4·5·4 = **1.280 (3º)**; falta de segurança 5·3·3·4·5 = **900 (4º)**; transporte público 4·5·3·3·4 = **720 (5º)**.

> [!EXAM]
> No slide, a tabela do evento lista a prioridade na ordem de numeração das linhas (segurança = 5, transporte = 4), mas pelos totais **segurança (900) vem antes de transporte (720)**. Confie no cálculo. E lembre: a apostila diz que **GUT só serve para priorizar problemas**; para soluções, use a **BASICO**.

## Matriz BASICO

> [!KEY]
> **BASICO** — prioriza **soluções** (também problemas ou processos). **B**enefícios para a empresa · **A**brangência · **S**atisfação do cliente interno · **I**nvestimento (nota **inversa**: quanto maior o investimento, menor a nota) · **C**liente externo satisfeito · **O**peracionalidade (facilidade). Notas de 5 a 1, prioridade pela **soma**. Desempate pela sigla **CIBOSA**.

## Plano de ação, riscos e controle

- **Plano de Ação 5W2H1S** — O quê (verbo no infinitivo), Quem (nome, ramal, área, e-mail), Quando (início/fim), Onde, Por quê (motivação), Como (gerúndio), Quanto ($), Status.
- **Plano de contingência / Análise de Problemas Potenciais** (Kepner & Tregoe) — problemas potenciais, probabilidade, gravidade, causas prováveis, **ações preventivas** e **ações contingenciais**.

> [!KEY]
> **FMEA (Failure Mode and Effects Analysis)** — "Risco é o efeito da incerteza nos objetivos" (**ISO 31000:2009**). Pontua cada risco por **Probabilidade de ocorrência**, **Impacto/Severidade** e **Detectabilidade**: quanto **maior a probabilidade e a severidade, maior o risco**; quanto **maior a detectabilidade, menor o risco**. Calcula-se o total **antes** da ação, define-se a ação e recalcula-se **depois**. Escala do slide: Risk grade 1 (muito baixo) a 5 (muito alto). Ilustração: Apollo 13, "Houston, we have a problem".

- **Auditoria — ação corretiva e controle:** identificação da não conformidade → acordo sobre a necessidade de ação corretiva → auditado propõe a ação → acordo de datas → auditado informa a execução → auditado verifica a eficácia → auditoria de acompanhamento → fechado (senão, volta).
- **Documentação (normalização):** POP (Procedimento Operacional Padronizado), IS (Instrução de Serviço), IN (Instrução Normativa). Passos do POP: codificação, campo de aplicação, mapeamento, análise de documentação interna/externa (leis), fluxograma, redação clara (quem, onde, como, quando), anexos, validação com envolvidos, responsabilidades por alteração/aprovação, aprovação, implantação e avaliação.

## Benchmarking

> [!KEY]
> **Benchmarking** — processo repetitivo e contínuo de obter e incorporar melhores práticas e desempenhos, dentro e fora da organização (FNQ, 2019). Tipos por objeto: **de processos**, **de produtos**, **de resultados**. Por estudo: **colaborativo** (ex.: pesquisa salarial), **corporativo**, **interno**; externo **competitivo** (concorrentes) ou **genérico** (não concorrentes com boas práticas). Princípio: aprender, **nunca copiar**.

## Teoria das Restrições (TOC)

Resumida em uma palavra: **FOCO** — "fazer o que deve ser feito e não fazer o que não deve ser feito". Em sistemas com muitas interdependências, pouquíssimos elementos (restrições) determinam o desempenho ("0,1% determinam 99,9%"). Para **não restrições**, "mais é melhor" só vale até um limiar — acima disso, mais é pior (ótimo local ≠ ótimo global). Contabilidade de ganhos (ganho, estoque, despesa operacional), **tambor-pulmão-corda**, **5 passos de focalização**; em projetos a restrição é a **corrente crítica**; no varejo, o fluxo de clientes. Referência: *A Meta* (Goldratt e Cox, 1984).

---

# 8. Indicadores e controle de processos

> [!KEY]
> **Indicador** (FNQ) — informação quantitativa ou qualitativa que expressa o desempenho de um processo em **eficiência, eficácia ou satisfação**, permitindo acompanhar a evolução e comparar. "Só se melhora o que se pode medir" (Lord Kelvin). Uma medida isolada é só **métrica** ("5 mil toneladas de aço"); vira indicador num contexto de avaliação ("5 mil t/mês ao preço X, confrontado com a estratégia de preço/tonelada").

**Vocabulário (apostila):** **indicador** = relação entre 2+ medições; **medida de desempenho** = medição isolada (nº de defeitos); **índice** = resultado numérico do indicador; **padrão** = valor de referência. **Problema = diferença entre o índice obtido e o padrão.**

| Tipo | Fórmula | Unidade |
|---|---|---|
| **Qualidade** | Total de erros/desvios ÷ total produzido × 100 | % |
| **Produtividade** | Total produzido ÷ recursos consumidos (ex.: 400 páginas ÷ 5 digitalizadores = 80 pág./digitalizador/hora) | **Nunca %** (unidades diferentes) |
| **Capacidade / Saída** | Total produzido ÷ intervalo de tempo (ex.: pacientes atendidos/mês) | un./tempo |

> [!EXAM]
> Indicador de **não qualidade** (ex.: 10% reprovados) motiva a melhoria; o mesmo dado pelo lado positivo (90% aprovados) pode gerar **acomodação**. Indicador de produtividade **não se expressa em percentual**. E **nunca use indicador para punir pessoas** — os dados passam a ser distorcidos.

**Por que usar indicadores:** monitorar desempenho nos vários níveis; avaliar aderência ao plano estratégico; estimar custos; base para planejamento; antecipar riscos; **determinar quais processos precisam de melhoria**; mostrar desempenho aos clientes; benchmarking.

**Equilibrar dimensões:** tempo, qualidade, custo (isolado não mostra a realidade), flexibilidade, inovação, impactos ambientais, segurança, governança e ética.

**Exemplos de medições:** WIP (work in process), índice médio de conclusão, **lead time = WIP ÷ taxa média de conclusão** (Lei de Little — o slide escreve "WIP/tempo médio de conclusão"), variação de demanda, rendimento de primeira passagem, tempo de parada, curva de aprendizagem, defeitos x capacidade sigma, grau de complexidade da tarefa.

**Critérios de avaliação de indicadores:** *estratégicos* — baseado nos requisitos do cliente, importância para o negócio (valor agregado), útil para metas, integrado à estratégia; *operacionais* — solidez e confiabilidade analítica, mensurabilidade, baixo custo de implementação.

**Ficha do indicador (exemplo de aula: Eficiência de corte):** nome; unidade (%); o que mede; responsável pela elaboração; frequência (diária, consolidação semanal); estratificações (por máquina, turno); meta (40%) e limites (inferior 35%); variáveis e setores que as fornecem; fórmula (horas de corte ÷ horas disponíveis); memorial de cálculo; variáveis que influenciam (refeições e feriados reduzem); responsáveis pela análise. Apostila: nome, **sigla única**, periodicidade, **objetivo com verbo no infinitivo de medição** (medir, apurar — nunca aumentar/reduzir), fonte, destino, fórmula.

**Detalhamento no BSC (Cerqueira Neto):** indicador, descrição, fórmula (A/B), unidade, critério de acompanhamento, frequência, responsável. **Drill down:** diretriz estratégica (otimizar processos industriais) → plano tático (TPM, erro zero, expansão) → plano operacional (nova linha, layout, inspeção).

**Problemas frequentes com indicadores:** estratégia mal comunicada; pessoas cobradas sem saber por quê e por quem; metas inatingíveis ou sem sentido; gestores focados só no próprio resultado; dados indisponíveis; **medir o que se consegue e não o que se deveria**; foco em punição e não em causas; avaliação de pessoas só por indicadores (vender muito acima da meta pode ser problema); risco de manipulação; analisar com metadados.

**Curva ótima da excelência:** **Eficiência** (processos — fazer certo) x **Eficácia** (resultados e metas — fazer a coisa certa); excelência = as duas.

## Governança de processos e pessoas

**Benefícios da governança de processos:** unidades comprometidas com seus processos; sistemas de informação aderentes às necessidades (regras de negócio atualizadas); conhecimento **impessoal e não proprietário**; difusão do conhecimento institucional; otimização de recursos; identificação de competências e alocação adequada de pessoas; orientação para revisões da estrutura organizacional.

**Fayol — 14 princípios** (Administração Clássica): divisão do trabalho, autoridade e responsabilidade, disciplina, unidade de comando, unidade de direção, subordinação do interesse individual ao geral, remuneração, centralização, cadeia escalar, ordem, equidade, estabilidade do pessoal, iniciativa, espírito de equipe — e as funções prever, organizar, comandar, coordenar, controlar.

**Fator humano (apostila 2.5):** o êxito das melhorias depende das pessoas — equipes de alta performance, ambiente propício à postura proativa, comitês de melhoria (Deming) formados por quem conhece o processo, atitude **preventiva** e não corretiva.

---

# 9. Referências do professor

**Bibliografia recomendada:** ARAÚJO, GARCIA e MARTINEZ, *Gestão de processos: melhores resultados e excelência organizacional* (Atlas, 2017); CAVALCANTI, *Modelagem de processos de negócios* (Brasport, 2017). Guia **BPM CBOK v4** (ABPMP). Ferramentas: DAYCHOUM, *40+20 Ferramentas e Técnicas de Gerenciamento* (Brasport, 2018). Prêmios e modelos de gestão: FNQ/MEG, Baldrige (NIST), Deming Prize (JUSE), BQF, Industrial Excellence Award; ISO 56002 (inovação). Taxonomia de referência: **APQC PCF** (Process Classification Framework, cross-industry).

---

# Recall Ativo

> [!RECALL]
> Defina processo segundo Rummler & Brache e explique o papel do fornecedor, do processador e do cliente.

> [!RECALL]
> Qual a diferença entre Gestão DE processos e Gestão POR processos? Dê uma ferramenta típica de cada.

> [!RECALL]
> Diferencie processos primários, de apoio e de controle e dê um exemplo de cada na Fábrica de Bolos da Vovó.

> [!RECALL]
> O que é um handoff e por que ele é o ponto mais frágil de um processo? Como as raias (swimlanes) ajudam?

> [!RECALL]
> Quais são as fases do ciclo de vida BPM (CBOK) e em qual delas se faz o AS-IS x TO-BE?

> [!RECALL]
> Quando a amplitude da mudança é alta, o processo atual vai para To Be ou Should Be?

> [!RECALL]
> Associe cada notação à sua origem: BPMN, UML, Fluxograma, EPC, IDEF, VSM.

> [!RECALL]
> Em BPMN, qual a diferença entre fluxo de sequência e fluxo de mensagem? E entre gateway exclusivo e paralelo?

> [!RECALL]
> Em que etapa do PDCA começa a análise de um processo? Qual a sequência-mestra até a solução?

> [!RECALL]
> PDCA x DMAIC: origem, quando usar e ferramentas típicas de cada.

> [!RECALL]
> Calcule a GUT de um problema com G=4, U=5, T=3. Qual o valor máximo possível? Para que a GUT NÃO serve?

> [!RECALL]
> O que significa cada letra da Matriz BASICO e por que o Investimento tem nota inversa?

> [!RECALL]
> Diferencie 5W1H de 5W2H. O que é o "S" do 5W2H1S?

> [!RECALL]
> No FMEA, como a detectabilidade afeta o risco? O que se compara antes e depois?

> [!RECALL]
> Por que um indicador de produtividade não pode ser expresso em percentual? Monte um indicador de qualidade e um de capacidade.

> [!RECALL]
> Escolha um processo da sua empresa e descreva, em 6 passos, como aplicaria AS-IS, GUT, Ishikawa, TO-BE, 5W2H e KPIs para melhorá-lo.
