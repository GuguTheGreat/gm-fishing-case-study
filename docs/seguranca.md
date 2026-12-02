# Segurança e privacidade

## Controles implementados no código e nas migrações
- Autenticação Supabase e verificação de associação administrativa.
- Row Level Security em tabelas de negócio; leitura pública limitada ao catálogo e configurações destinadas à vitrine.
- Funções SQL com autorização e permissões explícitas; rotinas administrativas verificam o usuário autenticado.
- Turnstile validado no servidor antes do registro público; a função de pedidos deve permanecer restrita ao papel do servidor após a migração de bloqueio.
- Chaves privadas em secrets do Worker, sem distribuição ao navegador. A chave publicável não substitui RLS.
- Validação de itens, quantidades e cálculo de preços no banco; respostas de erro sem detalhes internos.
- Cabeçalhos de segurança e cache restrito; o service worker não persiste respostas comerciais.
- Consentimento para Analytics e páginas informativas de privacidade.

## Limites e próximos controles
O sucesso do checkout não prova, isoladamente, que o acesso direto à RPC foi revogado. Revisar permissões reais após migrações, testar usuários com e sem autorização em ambiente controlado, habilitar MFA nas contas de infraestrutura e verificar restauração de backup. A política de privacidade precisa ser revisada pelo responsável comercial. Não se declara conformidade jurídica certificada ou auditoria externa.

## Política de publicação deste case
Não incluir código produtivo, tokens, identificadores de contas, chaves, registros de vendas, planilhas de custos, dados pessoais, prints de painéis de infraestrutura ou exportações. Exemplos usam dados fictícios. Imagens e nome da marca só devem ser publicados com autorização. Não publicar mecanismos internos detalhados que não sejam necessários para explicar a arquitetura.
