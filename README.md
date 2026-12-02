# GM Fishing | Estudo de caso

**Sistema web de catálogo e gestão comercial • V5.1 • Em produção**

[Conhecer a loja](https://gmfishing.com.br) · [Arquitetura](docs/arquitetura.md) · [Dados](docs/dados.md) · [Segurança](docs/seguranca.md) · [Evolução](docs/evolucao.md)

> Repositório de documentação de portfólio. O código de produção e os dados comerciais permanecem privados. A divulgação da marca e das imagens depende da autorização do responsável pela loja.

## Desafio
Uma loja de artigos de pesca precisava de um catálogo com variações de produtos, carrinho e atendimento via WhatsApp, sem checkout de pagamento integrado. O escopo evoluiu para gestão de vendas, estoque e finanças, mantendo a infraestrutura simples e o custo operacional reduzido.

## Minha participação
Levantamento de requisitos, definição de regras de negócio, escolha de soluções, configuração de infraestrutura, implantação incremental e testes funcionais em produção. A implementação de código e scripts contou com assistência de IA. O proprietário é responsável pelas operações comerciais e pela conferência dos dados de negócio.

## Solução
- Catálogo responsivo, busca, filtros, favoritos, banners e variações.
- Registro de intenção de compra antes do encaminhamento para o WhatsApp; confirmação comercial e pagamento externos ao site.
- Administração de produtos, pedidos, vendas, custos e imagens.
- Inventário com movimentações, kits de componentes compartilhados e custo médio ponderado, condicionado à ativação após contagem física.
- Financeiro gerencial: despesas, aportes, retiradas, entradas de mercadorias, indicadores e relatórios CSV/PDF via impressão.
- SEO, sitemap, Analytics com consentimento e Search Console.
- PWA instalável com contingência offline sem cache de dados comerciais.

## Arquitetura
![Diagrama de arquitetura](diagrams/arquitetura.svg)

**Stack:** JavaScript, HTML, CSS, Cloudflare Workers, PostgreSQL, Supabase Auth/Storage/Data API, Cloudflare Turnstile, Google Analytics, Search Console e padrões Web App Manifest/Service Worker.

O Worker entrega a interface e processa pedidos públicos protegidos. O painel usa a API do Supabase com sessão autenticada, sujeita às políticas RLS e às verificações de autorização das funções SQL. Não há pagamento integrado.

## Decisões de engenharia
| Decisão | Justificativa | Trade-off |
|---|---|---|
| Serverless | Menos infraestrutura a administrar | Dependência dos limites e disponibilidade dos provedores |
| Checkout via WhatsApp | Adequado ao atendimento da loja | Não confirma recebimento de pagamento nem conversão real |
| Validação no servidor | Evitar confiança em preços enviados pelo cliente | Exige configuração segura das credenciais e verificação externa |
| Histórico de custos | Preservar a rentabilidade de vendas concluídas | Custos desconhecidos exigem conferência |
| PWA sem cache comercial | Evitar dados de preço ou gestão desatualizados | Operação comercial depende de conexão |

## Evidências e limites
A implantação V5.1 e a instalação do PWA foram confirmadas por teste manual relatado durante o projeto. O fluxo Turnstile → registro do pedido → WhatsApp também foi testado e confirmado. O módulo financeiro foi reportado como operacional. Não há métricas verificadas de faturamento, desempenho, disponibilidade ou redução de custos para publicar. A ativação do inventário, a verificação final das permissões em produção e os testes de restauração não estão comprovados neste material.

## Documentação
- [Arquitetura e fluxos](docs/arquitetura.md)
- [Modelo lógico de dados](docs/dados.md)
- [Segurança e privacidade](docs/seguranca.md)
- [Histórico de versões](docs/evolucao.md)
- [Testes e próximos passos](docs/validacao.md)

Este estudo de caso não distribui código-fonte, dados de clientes, backups, valores financeiros internos ou credenciais.
