# Stakeholder Definition

## Executive Summary

- **What:** Plataforma multi-tenant de catálogo e checkout via WhatsApp Flows, começando por restaurantes no Brasil
- **Value Proposition:** Permite que restaurantes recebam pedidos estruturados e pagamentos pelo WhatsApp automaticamente — sem atendente manual, sem comissões de marketplace
- **Success Criteria:** Restaurantes processando pedidos reais via WhatsApp Flows com taxa de conclusão de checkout acima de 60%

## Core Business Problem

Restaurantes pequenos e médios no Brasil dependem de WhatsApp para receber pedidos, mas o processo é manual — um atendente lê mensagens, anota pedidos, confirma valores, e cobra. Em horário de pico, pedidos se perdem, itens saem errados, e clientes desistem. A alternativa são marketplaces (iFood, Rappi) que automatizam mas cobram 20-30% de comissão, inviabilizando a margem do negócio.

**Current Pain Points:**
- Pedidos via WhatsApp são manuais, lentos e propensos a erro
- Marketplaces resolvem automação mas cobram comissões abusivas
- Não existe solução que combine a conveniência do WhatsApp com automação de pedidos a custo acessível

**Desired Outcome:**
O restaurante configura seu cardápio uma vez no dashboard, e os clientes fazem pedidos completos (escolha de itens → carrinho → pagamento) direto pelo WhatsApp, via Flows. O dono recebe cada pedido estruturado no dashboard e por notificação no WhatsApp, sem precisar de atendente.

## Product Philosophy

1. **WhatsApp-native:** Toda a experiência do consumidor acontece dentro do WhatsApp via Flows. Sem links externos, sem apps para baixar, sem redirecionamentos
2. **Setup mínimo:** O restaurante configura o cardápio no dashboard e pronto. Sem integrações complexas, sem treinamento necessário
3. **Custo justo:** Modelo de precificação que substitua comissões de marketplace por valor fixo ou taxa significativamente menor
4. **Simplicidade sobre features:** Cada tela tem uma ação óbvia. Menos é mais — melhor fazer pouco e bem feito
5. **Mobile-first dashboard:** O dono do restaurante gerencia tudo pelo celular. O dashboard web funciona, mas a experiência mobile é prioridade

## Scope Lock

> Explicit boundaries prevent feature creep. Be specific.

### In Scope (v1)
- Dashboard web para o restaurante gerenciar cardápio (categorias, itens, preços, disponibilidade)
- Experiência de catálogo + carrinho + checkout via WhatsApp Flows para o consumidor
- Pagamento via PIX, cartão de crédito, e opção de pagamento na entrega
- Integração com Asaas como plataforma de pagamentos (sub-contas via API, split de pagamentos)
- Notificações de novos pedidos para o restaurante via WhatsApp
- Painel de pedidos no dashboard (visualizar, acompanhar status)
- Multi-tenancy — cada restaurante tem seu próprio catálogo e configurações
- Integração com WhatsApp Business API / Cloud API

### Explicitly Out of Scope
- App mobile nativo (dashboard é web responsivo)
- Sistema de entregas / tracking de entregador — o restaurante gerencia a entrega por conta própria
- Programa de fidelidade / cupons / promoções — feature futura
- Integração com sistemas de PDV/ERP existentes — feature futura
- Chat ao vivo / atendimento humano dentro da plataforma — fora do escopo v1
- Suporte a múltiplos idiomas — apenas português (Brasil)
- Relatórios avançados / analytics — v1 tem apenas lista de pedidos

## Success Metrics

| Metric | Target | How Measured |
|--------|--------|--------------|
| Taxa de conclusão de checkout | >60% dos carrinhos iniciados | Tracking de eventos no fluxo WhatsApp |
| Tempo médio do pedido (consumidor) | <2 minutos do início ao pagamento | Timestamps dos eventos do Flow |
| Pedidos por restaurante/dia | >10 pedidos/dia após 30 dias de uso | Contagem no banco de dados |
| Onboarding do restaurante | <30 minutos do cadastro ao primeiro pedido teste | Tracking de eventos no dashboard |
| NPS do restaurante | >50 | Pesquisa mensal |

## User Flow Summary

### Consumer Flow (WhatsApp)
1. **Entry:** Cliente manda mensagem para o WhatsApp do restaurante
2. **Catalog:** WhatsApp Flow apresenta o cardápio com categorias e itens
3. **Cart:** Cliente adiciona itens ao carrinho, ajusta quantidades
4. **Checkout:** Cliente escolhe forma de pagamento (PIX / cartão / na entrega) e confirma endereço de entrega
5. **Payment:** Processamento do pagamento (ou registro do pedido para pagamento na entrega)
6. **Confirmation:** Cliente recebe confirmação do pedido com resumo e estimativa

### Restaurant Owner Flow (Dashboard)
1. **Onboarding:** Dono se cadastra, conecta número do WhatsApp Business
2. **Setup:** Configura cardápio (categorias, itens, preços, fotos)
3. **Go Live:** Ativa o bot — clientes começam a pedir
4. **Operations:** Recebe notificações de pedidos, gerencia status (confirmado → preparando → saiu para entrega → entregue)
5. **Return Trigger:** Pedidos chegando = receita entrando. Dashboard mostra volume e status em tempo real

## Payment Platform

**Provider:** Asaas (https://www.asaas.com)
**Model:** Marketplace com sub-contas — cada restaurante é uma sub-conta criada via API. A plataforma faz split automático (nossa taxa + repasse ao restaurante).

### Onboarding do Restaurante (sub-conta Asaas)
Campos obrigatórios: nome, email, CPF/CNPJ, celular, faturamento mensal, endereço completo (rua, número, bairro, CEP). Sub-conta é criada via API durante o onboarding no dashboard — o restaurante não precisa acessar o Asaas diretamente.

**Limitação inicial:** Avaliação regulatória de 60 dias (máx. 10 sub-contas, R$2.000/sub-conta). Contatar equipe comercial Asaas para acelerar quando escalar.

### Dados do Consumidor por Método de Pagamento

| Método | Dados obrigatórios do cliente | Fricção |
|--------|------------------------------|---------|
| **PIX** | Nome + CPF | Muito baixa |
| **Cartão de crédito** | Nome + CPF + email + telefone + CEP + número | Média (requisito antifraude das bandeiras) |
| **Pagamento na entrega** | Endereço de entrega (já coletado no checkout) | Nenhuma adicional |

**Estratégia:** PIX como método padrão (dominante no Brasil, menor fricção). Cartão de crédito disponível mas coleta dados extras apenas quando selecionado. Para entrega, o endereço já foi informado no checkout e pode ser reaproveitado para validação do cartão.

### Taxas Aproximadas
- PIX: ~R$0,99–1,99 por transação
- Cartão de crédito: R$0,49 + ~1,99% por transação

### Alternativa Avaliada
Iugu como backup caso a limitação de 60 dias do Asaas se torne bloqueante em escala. Oferece splits mais flexíveis por fatura. Stripe descartado para v1 (taxas mais altas ~4%, PIX via parceria EBANX, menos BR-nativo).

## AI Task Generation Notes

- **Always respect the Scope Lock.** Do not suggest features listed as out of scope.
- **Align with Product Philosophy.** Every task should reflect the guiding principles above — especially "WhatsApp-native" and "Setup mínimo."
- **Target Success Metrics.** Prioritize work that improves checkout completion rate and reduces onboarding time.
- **Reference this document** when making prioritization or scope decisions.
- **Language:** The product UI and consumer-facing content is in Brazilian Portuguese. Code, docs, and technical content can be in English.
