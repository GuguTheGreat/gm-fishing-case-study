# Modelo lógico de dados

Representação simplificada, baseada nas migrações e no código da V5.1. As setas são vínculos lógicos; nem todos correspondem a chaves estrangeiras físicas.

```mermaid
flowchart LR
 C[Categorias] --> P[Produtos e variantes JSONB]
 P -. referência por item .-> O[Pedidos: itens JSONB]
 P -. chave de item .-> K[Custos unitários]
 P -. chave de item .-> I[Contagens de estoque]
 I --> M[Movimentações de estoque]
 P -. composição .-> Q[Componentes de kits]
 O -. conclusão ou cancelamento .-> M
 K -. snapshot na conclusão .-> O
 A[Administradores] -. autoriza .-> F[Lançamentos de caixa]
 A -. autoriza .-> O
```

| Entidade | Papel |
|---|---|
| Categorias/produtos | Catálogo; variações em JSONB |
| Configurações da loja | Dados de apresentação públicos |
| Administradores | Associação ao usuário autenticado |
| Pedidos | Status, itens JSONB, valores e snapshots de custos |
| Custos | Custo unitário por produto ou variante |
| Contagens/configuração | Quantidade, estoque mínimo e ativação de inventário |
| Movimentações | Histórico de alterações de estoque |
| Componentes de kits | Quantidade de peças por kit |
| Lançamentos de caixa | Despesas, compras, aportes, retiradas e cancelamentos |

## Regras de negócio
- Pedidos pendentes não equivalem a vendas ou reservas. A conclusão confirma a venda.
- Com inventário ativado, conclusão baixa estoque; cancelamento de venda concluída reverte a baixa. Saldo insuficiente impede conclusão.
- Custo médio = (quantidade anterior × custo anterior + quantidade adquirida × custo novo) / quantidade total. Se houver saldo anterior sem custo, a entrada com custo médio é bloqueada até corrigir o cadastro.
- Kits derivam custo dos componentes. Um custo desconhecido não deve ser interpretado como zero.
- Preços e custos históricos são preservados na conclusão. Vendas concluídas não são livremente editáveis.
- Compras de mercadoria e retiradas não são despesas operacionais no demonstrativo. O caixa gerencial considera vendas concluídas recebidas; não há conciliação bancária nem contas a receber parceladas.

## Evolução possível
Normalizar itens de pedido se consultas analíticas exigirem; desenvolver testes de transações concorrentes, reconciliação de caixa e rotinas de backup/restauração. Não se apresenta aqui o esquema de produção completo.
