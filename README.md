# GM Fishing | Estudo de caso

**Catálogo digital e gestão comercial · V5.1 · Em produção**

[![Status: em produção](https://img.shields.io/badge/status-em%20produção-16865d)](https://gmfishing.com.br) ![Arquitetura: serverless](https://img.shields.io/badge/arquitetura-serverless-f38020) ![Aplicativo: PWA](https://img.shields.io/badge/aplicativo-PWA-087b99)

[Conhecer a loja](https://gmfishing.com.br) · [Demonstração](#demonstração-visual) · [Arquitetura](docs/arquitetura.md) · [Dados](docs/dados.md) · [Segurança](docs/seguranca.md) · [Evolução](docs/evolucao.md)

> Estudo de caso de Engenharia de Software. O código de produção e os dados comerciais permanecem privados. A divulgação da marca e das imagens depende da autorização do responsável pela loja.

![Página inicial da GM Fishing, com banner de inauguração e navegação da loja](screenshots/01-home.png)

*Captura do sistema publicado, em 02/12/2026.*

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

## Demonstração visual

Capturas reais da V5.1, fornecidas em 02/12/2026. As imagens foram recortadas para remover elementos pessoais do navegador e do aparelho; indicadores internos foram ocultados nas telas administrativas. Não são protótipos nem dados de vendas simulados.

### 1. Catálogo e vitrine

![Categorias e produtos em destaque](screenshots/02-catalogo.png)

Navegação por categorias, produtos em destaque, preços públicos e favoritos. O catálogo também oferece busca e filtros.

### 2. Detalhes do produto

![Modal com galeria, descrição e especificações de um produto](screenshots/03-produto.png)

A interface centraliza fotografias, características técnicas, preço, compartilhamento e adição ao carrinho. Produtos com variações permitem selecionar opções quando aplicável.

### 3. Carrinho e atendimento

![Carrinho com três itens, quantidades, total e botão de envio pelo WhatsApp](screenshots/04-carrinho.png)

O visitante reúne itens em um pedido. O sistema registra uma intenção de compra antes de encaminhar o atendimento pelo WhatsApp; não há pagamento integrado.

### 4. Painel administrativo

![Painel de produtos com indicadores internos ocultados, busca e filtros](screenshots/05-administracao.png)

Gerenciamento centralizado de produtos, categorias, vendas, custos, estoque, financeiro e configurações. A administração exige autenticação e autorização.

### 5. Estoque e movimentações

![Tela de conferência inicial do inventário com indicadores internos ocultados](screenshots/06-estoque.png)

Inventário com conferência física, busca por item e filtros. A captura demonstra a etapa de configuração: as baixas automáticas dependem da contagem inicial e da ativação pelo responsável.

### 6. Financeiro e caixa

![Tela de financeiro com filtros por período e botões de exportação](screenshots/07-financeiro.png)

Interface de relatórios gerenciais com seleção de período, exportação CSV e impressão em PDF. Os valores internos não são exibidos neste material; a imagem não comprova resultados financeiros.

### 7. Experiência mobile e PWA

<table>
<tr>
<td align="center" width="65%"><strong>Interface mobile</strong></td>
<td align="center" width="35%"><strong>Aplicativo instalado</strong></td>
</tr>
<tr>
<td align="center"><img src="screenshots/08-mobile.png" width="310" alt="Catálogo em dispositivo móvel, com banner, categorias e produtos" /></td>
<td align="center"><img src="screenshots/09-pwa.png" width="118" alt="Recorte do ícone GM Fishing instalado na tela inicial do Android" /></td>
</tr>
</table>

Layout responsivo e instalação como Progressive Web App (PWA), confirmada em Android. O recorte mostra apenas o ícone instalado; demais aplicativos e elementos pessoais foram excluídos. A operação comercial requer conexão com a internet.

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
A implantação V5.1 e a instalação do PWA foram confirmadas por teste manual relatado durante o projeto e pelas capturas acima. As capturas documentam a interface, não constituem auditoria independente nem prova de execução de todas as regras de negócio. O fluxo Turnstile → registro do pedido → WhatsApp também foi testado e confirmado. O módulo financeiro foi reportado como operacional. Não há métricas verificadas de faturamento, desempenho, disponibilidade ou redução de custos para publicar. A ativação do inventário, a verificação final das permissões em produção e os testes de restauração não estão comprovados neste material.

## Documentação
- [Arquitetura e fluxos](docs/arquitetura.md)
- [Modelo lógico de dados](docs/dados.md)
- [Segurança e privacidade](docs/seguranca.md)
- [Histórico de versões](docs/evolucao.md)
- [Testes e próximos passos](docs/validacao.md)

Este estudo de caso não distribui código-fonte, dados de clientes, backups, valores financeiros internos ou credenciais.
