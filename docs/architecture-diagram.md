# Diagrama de Arquitetura

Descreve como os componentes de software interagem.

```mermaid
graph TD
    subgraph "Cliente (Browser)"
        A[Nuxt 3 SPA]
    end

    subgraph "Servidor"
        B(Servidor Web/Proxy - ex: Nginx)
        C[Backend API - Rails 8]
        D[Servidor WebSocket - Action Cable]
        E[Banco de Dados - PostgreSQL]
    end

    A -- "Requisições HTTP/S (API RESTful)" --> B
    B -- "Proxy" --> C
    A -- "Conexão WebSocket (WSS)" --> D
    C -- "Lê/Escreve Dados" --> E
    D -- "Publica/Inscreve-se em eventos" --> C
```
