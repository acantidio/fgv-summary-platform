# Entregas do grupo (BPMN Solutions) — Exercício Fábrica de Bolos da Vovó

> Trabalho do grupo de André — não é gabarito oficial.

## Entrega 2 — Mapa da Cadeia de Valor (imagem)

- **Principais fornecedores:** matéria-prima (farinha, ovos, fermento, leite); embalagens; equipamentos (fornos).
- **Principais insumos:** matéria-prima homologada; embalagens; equipamentos; mão de obra (gestão, produção, atendimento); receitas e novos sabores.
- **Processos primários (o que o cliente percebe):** atender pedido, produzir e embalar → transferir o padrão ao franqueado → dar suporte ao franqueado → vender e implantar novas franquias.
- **Processos de apoio (viabilizam os primários):** desenvolver receitas e produtos (P&D); homologar fornecedores e compras; comprar e distribuir insumos; gerir BOLOSYSTEM, marketing e finanças; gerir pontos comerciais e pessoas.
- **Processos de controle (planejam, medem e corrigem):** monitorar desempenho; auditar lojas; gerir contratos e regras de franquia; garantir conformidade sanitária; planejar estratégia e sucessão.
- **Produtos/outputs:** bolos (5 linhas, +100 opções); direito de uso da marca e know-how; fichas técnicas e manual de processos; suporte operacional; insumos distribuídos; campanhas de marketing.
- **Mercado receptor:** franqueados (~90 proprietários de 250 lojas, fora do RJ); lojas próprias (50 unidades no RJ).
- **Mercado consumidor:** consumidor final de bolo em todo o país — famílias com festas e aniversários, escritórios (pedidos à tarde), público de "loja de bairro".

## Entrega 3 — Modelo BPMN (imagem, feito no HEFLO): Pedido x Produção x Embalagem/Entrega

- **Pools:** Cliente; BOLOSYSTEM; Loja da rede (raias: Atendimento · Produção/cozinha · Embalagem e entrega).
- **Atendimento:** evento de início de mensagem "Pedido recebido" (balcão, telefone, WhatsApp, site, iFood) → Receber pagamento → gateway exclusivo "Pagamento confirmado?" (Não → fim "Pedido não concluído") → Registrar pagamento no BOLOSYSTEM (fluxo de mensagem ao sistema) → gateway "Há bolo pronto?" (Sim → vai direto para embalagem; Não → Gerar ordem de produção).
- **Produção (cozinha):** Consultar ficha técnica do bolo → Separar ingredientes → Preparar massa → Assar bolo → evento intermediário de tempo "Tempo de descanso cumprido".
- **Embalagem e entrega:** gateway de convergência → Embalar bolo para viagem → gateway "Forma de retirada?" (Retirada imediata; Encomenda → evento de mensagem "Cliente chegou para retirar"; Entrega → Despachar bolo para entrega → fim "Bolo despachado") → Entregar bolo no balcão → fim "Bolo retirado pelo cliente".
- **Regra de ouro modelada:** o bolo só vai ao forno depois do pagamento registrado no BOLOSYSTEM e da ordem de produção (handoffs Atendimento → Cozinha → Embalagem explícitos nas raias).
