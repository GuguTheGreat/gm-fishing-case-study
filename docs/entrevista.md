# Preparação para entrevistas

**Apresentação em 60 segundos:** A GM Fishing começou como um catálogo de pesca com pedidos via WhatsApp. Trabalhei na definição dos requisitos e regras comerciais, na configuração de uma arquitetura serverless com Cloudflare e Supabase, nas implantações e nos testes. Com implementação assistida por IA, evoluímos para vendas, inventário, finanças e PWA. Um desafio importante foi garantir que o checkout registrasse uma intenção de compra sem tratar isso como venda paga. Outro foi proteger o registro de pedidos com validação no servidor, preservando o acesso administrativo. O sistema está publicado; as próximas prioridades são validação de restauração, inventário e testes automatizados.

| Pergunta | Pontos para explicar com suas palavras |
|---|---|
| Por que serverless? | Menos manutenção de servidor; dependência dos provedores e limites |
| O que é RLS? | Regras de acesso por linha do banco; não é apenas esconder botões |
| O que evita pedido fraudulento? | Token validado no servidor, itens validados, permissões da RPC; não é proteção absoluta |
| Por que preço calculado no banco? | Não confiar no valor enviado pelo navegador |
| Diferença entre caixa e lucro? | Compra de estoque afeta caixa, custo entra no resultado quando vendido |
| Como funciona o PWA? | Manifesto, service worker, modo standalone e fallback offline |
| O que você fez e o que a IA fez? | Descreva sua contribuição real, sem atribuir a si código que não compreende |
| O que melhoraria? | Modularização, CI, testes de integração, monitoramento e restore |

## Exercício antes da entrevista
Explique cada componente sem consultar a documentação. Revise o código privado com autorização, pratique JavaScript, SQL, HTTP, transações, autenticação e Git. Saiba demonstrar o caso com dados fictícios e explicar as limitações.
