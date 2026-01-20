# Fluxo de Usuário (User Flow)

1.  **Autenticação de Usuário**
    - O usuário acessa a aplicação.
    - Se não estiver logado, é direcionado para a tela de Login/Cadastro.
    - O usuário pode se cadastrar fornecendo nome, e-mail e senha.
    - O usuário pode se logar com e-mail e senha.

2.  **Gerenciamento de Contatos**
    - Após o login, o usuário visualiza sua lista de chats e contatos.
    - Existe uma função para "Adicionar Contato" (ex: busca por e-mail ou nome de usuário).
    - Ao encontrar e adicionar, um convite de contato é enviado.
    - O destinatário recebe uma notificação e pode `Aceitar` ou `Recusar`.
    - Se o convite for aceito, ambos os usuários aparecem na lista de contatos um do outro.

3.  **Chat Privado (1-para-1)**
    - O usuário clica em um contato na sua lista para iniciar uma conversa.
    - A janela de chat correspondente é aberta.
    - Mensagens são enviadas e recebidas em tempo real.

4.  **Gerenciamento de Grupos**
    - O usuário pode iniciar a criação de um "Novo Grupo".
    - Ele define um nome e, opcionalmente, uma imagem para o grupo.
    - Seleciona dois ou mais contatos para adicionar ao grupo.
    - O usuário que cria o grupo é automaticamente definido como `admin`.
    - O `admin` do grupo pode adicionar ou remover outros membros e promover outros membros a `admin`.

5.  **Chat em Grupo**
    - O usuário clica em um grupo na sua lista de chats.
    - A janela de chat do grupo é aberta.
    - Mensagens enviadas são vistas por todos os membros ativos no grupo.
