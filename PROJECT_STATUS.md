# LingerieFlow v0.2 — Gestão e rede comercial

## Entregue
- Preserva produtos, estoque, vendas, estornos, distribuição, recebimentos, reposição e recomendações básicas da versão 0.1.
- Super Admin: MRR contratado, ARR projetado, ticket médio, recebimentos, vencidos, usuários informados e vínculos, planos editáveis com preços/limites/benefícios, cadastro/edição de empresas, histórico de cobranças, lançamento manual parcial ou total de pagamentos com data e forma.
- Fábrica: galeria de produtos, upload de imagens, perfil editável de revendedoras com contatos/endereço/observações, cadastro de distribuidores, vínculos, gestão comercial com gráficos de ranking e cidades e extrato de comissões.
- Revendedora: comissão gerada e extrato por venda, mantendo estoque e vendas.
- Distribuidor: quarto login demonstrativo, carteira vinculada, vendas e comissão, registro de entrega física separado do recebimento que movimenta estoque.
- Migração local de v1 para v2: dados anteriores mantidos e comissões retroativas demonstrativas preenchidas com as hipóteses iniciais. Novas vendas guardam as taxas e o vínculo da venda; alterações posteriores não alteram seu extrato.
- Fotos carregadas são reduzidas e armazenadas no navegador; não foram incluídas fotos reais nos cadastros de demonstração.

## Testes
- Node: `node tests/core.test.js` e `node tests/commercial.test.js` passaram, incluindo comissão, taxa histórica, estorno, entrega, pagamento parcial e quitação.
- Chromium/Playwright: quatro perfis, edição de plano, pagamento parcial, upload de PNG de teste, edição de contato, distribuição, entrega, recebimento, venda, comissão, navegação mobile revendedora (390px). Sem exceções JS no fluxo final. HTML carregado diretamente com armazenamento simulado; a persistência real no computador do usuário não foi testada.

## Decisões e limitações
- A aplicação é HTML/CSS/JS local; não é um SaaS seguro para produção. Perfis e dados são demonstrativos, não são uma barreira de segurança. Não use dados reais.
- Suposição a validar: comissão de 30% da revendedora e 10% do distribuidor calculadas diretamente sobre o preço da venda confirmada, sem deduzir impostos ou outros custos. Taxas editáveis. O restante é repasse bruto à fábrica, não lucro. Estornos retiram a comissão gerada. Ainda não há acerto, contas a pagar da rede, parcelamento, regras por contrato ou prova de pagamento.
- Valores de planos são hipóteses comerciais. MRR é soma dos preços atuais das empresas ativas, não faturamento fiscal ou valor efetivamente recebido; ARR é projeção. Equipe interna é quantidade declarada. Não existem usuários reais por empresa, restrições por plano, pagamento automático, webhooks ou faturamento fiscal.
- Sem autenticação real, banco remoto, sincronização, auditoria, proteção multiempresa real, controle de sessões, contas geradas para novos cadastros, armazenamento de fotos remoto, LGPD operacional ou revisão de segurança.
- Próximo passo: validar contratos de comissão e fluxo da distribuição com a fábrica; implementar acertos de comissão e autenticação/banco/segurança antes de piloto com dados reais. Depois, integração de cobrança e publicação.
