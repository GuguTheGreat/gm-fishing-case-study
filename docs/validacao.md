# Validação

| Cenário | Evidência / situação |
|---|---|
| Checkout protegido e registro de pedido | Confirmado por teste manual relatado e visualização no painel |
| WhatsApp | Encaminhamento confirmado; envio efetivo não medido |
| Financeiro V5.0 | Funcionamento confirmado pelo responsável pelo teste; cobertura detalhada não registrada |
| Instalação PWA | Confirmada manualmente pelo usuário |
| Offline em todos os navegadores | Não comprovado em dispositivo real neste material |
| Bloqueio de acesso direto ao registro público | Migração existente; saída final de privilégios não fornecida neste case |
| Estoque automático e custo médio em produção | Depende de ativação e contagem; confirmação pendente |
| Restore completo | Não comprovado |
| Desempenho e disponibilidade | Sem métricas coletadas para este case |

## Plano de regressão recomendado
1. Usar ambiente de homologação com dados fictícios.
2. Testar catálogo, variações, favoritos e carrinho, inclusive em telas pequenas.
3. Validar checkout aceito e recusado; confirmar que o pedido é criado apenas após verificação.
4. Verificar acesso de visitante e usuário autenticado sem privilégios administrativos.
5. Simular conclusão/cancelamento, saldo insuficiente e kit compartilhado após inventário ativado.
6. Conferir custo médio, custo desconhecido, cancelamento de lançamento, relatórios e distinção caixa/resultado.
7. Testar PWA online/offline e atualização de versão; verificar que o cache não contém dados de negócio.
8. Restaurar backups em projeto isolado e documentar resultado.

Não são resultados de uma auditoria independente. Nenhum teste ativo de segurança foi executado no ambiente publicado para gerar esta documentação.
