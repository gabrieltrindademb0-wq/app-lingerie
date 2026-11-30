# LingerieFlow — v0.1

## Entregue
- Landing page e tela de login demonstrativo, três perfis pré-configurados.
- Layout responsivo, tema claro/escuro, navegação móvel do revendedor.
- Super Admin: empresas, status local, planos ilustrativos.
- Fábrica: produtos/SKUs, revendedores, vendas, estoque interno/externo/em trânsito, distribuição, reposição, análise de demanda.
- Revendedor: vendas individuais, estorno, estoque, solicitações de reposição, recebimentos.
- Dados fictícios e persistência local; validações de saldo e escopo em funções JavaScript.
- Sugestões de produção determinísticas, não previsão por IA; dados ausentes são sinalizados. Margem bruta usa custo cadastrado de referência, não custo real de aquisição.

## Testes realizados
- `node --check app.js` e `node --check core.js`: aprovados.
- `node tests/core.test.js`: aprovado (envio, recebimento único, venda, estorno, reposição, estoque insuficiente, quantidade inválida, escopo lógico).
- Chromium/Playwright: interface dos três perfis, fluxo envio > recebimento > venda, desktop e largura mobile de 390 px; sem exceções JS nos fluxos testados. O ambiente bloqueou navegação file:// e localhost, portanto o teste visual carregou HTML diretamente com armazenamento em memória simulado. Persistência real no navegador do usuário não foi validada.

## Decisões e limitações
Para permitir abertura sem instalações, esta entrega usa HTML/CSS/JS sem dependências, em vez de Next.js/Supabase. Não é uma implementação completa dos 40 capítulos da especificação. Login e separação de perfis são demonstrativos e contornáveis; não usar em produção. As contas são fixas. Não há autenticação externa, sincronização, faturamento, cadastro de contas por convite, relatórios exportáveis, consignação, controle fiscal, catálogo público, fotos, carrinho com múltiplos itens, PWA instalável, auditoria de segurança, nem integração ERP. A recomendação de produção é indicativa e não considera capacidade, produção em andamento, sazonalidade ou estoque externo redistribuível. A lógica local não protege contra concorrência de abas/dispositivos. Os pedidos aprovados geram envio; o recebimento é acompanhado na tela de distribuição. Valores de planos não são cobranças.

## Próxima etapa recomendada
1. Validar o fluxo com uma fábrica piloto usando somente dados fictícios.
2. Migrar para aplicação hospedada com autenticação real e banco PostgreSQL/Supabase, memberships multiempresa e políticas RLS com testes de isolamento.
3. Implementar movimentações transacionais e idempotência no servidor, convites, auditoria, backup, controle de acesso e regras de assinatura.
4. Revisar cálculos de demanda com dados reais autorizados, cobertura, qualidade e sazonalidade; implementar testes de concorrência e segurança.
5. Integrar pagamentos em sandbox e validar webhooks antes de publicar.
6. Revisar LGPD, contratos, acessibilidade e segurança antes de receber dados reais.
