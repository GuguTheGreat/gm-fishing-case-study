# Arquitetura

## Componentes
| Componente | Responsabilidade |
|---|---|
| Navegador/PWA | Interface, carrinho, favoritos, sessão administrativa |
| Cloudflare Worker | Entrega de HTML, CSS, JS, SEO, manifesto, service worker e API de pedidos |
| Turnstile | Verificação de visitante, validada pelo Worker |
| Supabase | PostgreSQL, API de dados, autenticação, armazenamento de imagens |
| WhatsApp | Canal de atendimento e confirmação comercial |
| Analytics/Search Console | Eventos consentidos e acompanhamento de indexação |

![Arquitetura](../diagrams/arquitetura.svg)

## Sequência de checkout
```mermaid
sequenceDiagram
    actor C as Cliente
    participant B as Navegador
    participant W as Worker
    participant T as Turnstile
    participant D as Supabase
    participant A as WhatsApp
    C->>B: Finalizar carrinho
    B->>T: Solicitar verificação
    T-->>B: Token
    B->>W: Pedido, quantidades, token
    W->>T: Validar token no servidor
    alt Validação aceita
        W->>D: Registrar intenção via RPC
        D->>D: Validar produtos e calcular preços
        D-->>W: Número e total
        W-->>B: Confirmação de registro
        B->>A: Abrir mensagem de atendimento
    else Validação recusada ou falha
        W-->>B: Erro; não registrar pedido
    end
```
A abertura do WhatsApp não prova envio da mensagem, pagamento ou venda concluída. O identificador de requisição permite tratar repetição do registro.

## Casos de uso
```mermaid
flowchart LR
    C[Cliente] --> U1([Consultar catálogo])
    C --> U2([Montar carrinho])
    C --> U3([Solicitar atendimento])
    A[Administrador] --> U4([Gerenciar produtos])
    A --> U5([Confirmar ou cancelar venda])
    A --> U6([Contar estoque e registrar compras])
    A --> U7([Consultar financeiro])
    A --> U8([Registrar despesas e aportes])
```

## PWA
Manifesto com modo standalone e ícones; service worker usa rede para navegação e mantém apenas página, CSS e ícone de contingência no seu cache. O carrinho e preferências podem usar armazenamento local do navegador, que é distinto do cache do service worker. Sem conexão, não há fila de pedidos ou administração offline.

## Limitações arquiteturais
Frontend e rotas estão agregados em um Worker; separar módulos e adicionar testes automatizados facilitaria manutenção. O painel utiliza a API do Supabase diretamente com sessão autenticada; o Worker intermedeia especificamente o checkout público. Serviços externos impõem limites operacionais. Não há microserviços independentes ou gateway de pagamentos.
