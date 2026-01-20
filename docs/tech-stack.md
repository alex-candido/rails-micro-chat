# Tech Stack

## Backend (Ruby on Rails 8)

-   **Core:** Ruby on Rails 8 (API-only)
-   **Banco de Dados:** PostgreSQL
-   **Servidor Web:** Puma
-   **Comunicação em Tempo Real:** Action Cable
-   **Cache & Jobs:** Redis, Sidekiq

### Principais Gems

-   `pg`: Driver para o banco de dados PostgreSQL.
-   `devise` e `devise-jwt`: Para autenticação de usuário baseada em tokens JWT.
-   `pundit`: Para controle de autorização e permissões (ex: admin de grupo).
-   `fast_jsonapi` ou `active_model_serializers`: Para serializar dados em formato JSON de forma eficiente.
-   `rspec-rails`, `factory_bot_rails`, `faker`: Para a suíte de testes e para gerar dados de exemplo.
-   `sidekiq`: Para processamento de tarefas em background (ex: notificações).
-   `redis`: Para dar suporte ao Action Cable em produção e para caching.
-   `cors`: Para gerenciar o Cross-Origin Resource Sharing com o frontend Nuxt.

## Frontend (Nuxt 3)

-   **Core:** Nuxt 3 (com Vue.js 3)
-   **Estilização:** Tailwind CSS
-   **Requisições HTTP:** Axios

### Principais Libs

-   `@nuxtjs/tailwindcss`: Para integração nativa do Tailwind CSS com Nuxt.
-   `pinia`: Para gerenciamento de estado global da aplicação.
-   `@pinia-plugin-persistedstate/nuxt`: Para persistir o estado do Pinia no local storage (manter o usuário logado).
-   `axios`: Cliente HTTP para realizar requisições à API Rails.
-   `@formkit/nuxt`: Para criar formulários de maneira declarativa e com validações.
-   `dayjs`: Para manipulação e formatação de datas e horas (ex: timestamps de mensagens).
-   `@headlessui/vue`: Para criar componentes de UI acessíveis e não estilizados, que funcionam bem com Tailwind CSS.
-   `socket.io-client` ou `actioncable-vue`: Para conectar com o servidor Action Cable do Rails.
