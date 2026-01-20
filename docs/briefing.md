# Briefing do Projeto: Rails Micro-Chat

## 1. Título

Rails Micro-Chat

## 2. Descrição

Uma aplicação de webchat em tempo real inspirada no WhatsApp. A arquitetura consistirá em um backend API construído com Ruby on Rails 8 e um frontend desacoplado construído com Nuxt 3 (Vue.js).

O sistema permitirá que os usuários se cadastrem, gerenciem uma lista de contatos, iniciem conversas privadas (1-para-1), criem grupos de chat, gerenciem os membros e as permissões desses grupos, e troquem mensagens em tempo real.

## 3. Requisitos Não Funcionais

- **Escalabilidade:** A arquitetura deve ser projetada para escalar horizontalmente. A API Rails pode ser implantada em múltiplos servidores/containers, e o Action Cable pode ser escalado usando Redis Pub/Sub para sincronizar instâncias.
- **Indexação:** O banco de dados PostgreSQL deve ter índices otimizados nas chaves estrangeiras (ex: `user_id`, `chat_id`) e em colunas frequentemente consultadas (ex: `email` em `users`) para garantir a performance das queries, especialmente na tabela de `messages`.
- **Cache:** Utilizar cache (ex: Redis ou Memcached) para armazenar dados frequentemente acessados e que não mudam constantemente, como perfis de usuário, listas de contatos e sessões, reduzindo a carga no banco de dados.
- **Segurança de Dados:**
    - **Autenticação:** A comunicação entre o client e o servidor deve ser protegida por tokens (ex: JWT).
    - **Criptografia:** Senhas devem ser armazenadas com hash (ex: bcrypt). A comunicação deve ocorrer sobre HTTPS.
    - **Autorização:** Acesso a chats e mensagens deve ser rigorosamente controlado, garantindo que um usuário só possa ver o conteúdo ao qual tem permissão.
- **Processamento em Tempo Real:** As mensagens devem ser entregues com baixa latência utilizando WebSockets (Action Cable), proporcionando uma experiência de comunicação instantânea.
- **Redundância de Dados:** O banco de dados PostgreSQL deve ser configurado em um ambiente com backups regulares e, idealmente, com replicação (primário-secundário) para garantir a durabilidade dos dados e alta disponibilidade.
