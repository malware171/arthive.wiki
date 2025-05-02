## Apresentação
https://youtu.be/jusvXj3N3mk

## Sobre o Modelo do Banco

O banco de dados do ArtHive foi desenvolvido para dar suporte completo ao fluxo de pedidos de arte. Ele garante que o sistema consiga gerenciar usuários, obras, pedidos, pagamentos e a comunicação entre cliente e artista de forma organizada e eficiente.


## Modelo

![ModelagemDb](https://github.com/user-attachments/assets/abdc8bcc-f139-4a7a-a22a-9e0e4f0f0571)

## Notificações no Sistema ArtHive

As notificações são essenciais para manter os usuários informados sobre ações importantes em tempo real, como novas mensagens, envio de prévias ou alterações em pedidos.

### Relacionamentos

- `notification.user_id` → `user.user_id`
- `notification.message_id` → `message.message_id`

---

## Relacionamentos entre Tabelas

### 1:N (Um para Muitos)

Relações onde **um registro se relaciona com muitos**:

| Tabela Pai | Tabela Filha     | Explicação |
|------------|------------------|------------|
| `user`     | `notification`   | Um usuário pode receber várias notificações. |
| `artist`   | `artworks`       | Um artista pode ter várias obras cadastradas. |
| `client`   | `orders`         | Um cliente pode fazer vários pedidos. |
| `order`    | `preview_image`  | Um pedido pode gerar várias prévias (revisões). |
| `order`    | `message`        | Um pedido pode ter várias mensagens associadas. |

---

### N:N (Muitos para Muitos)

Relacionamentos onde **ambos os lados podem se repetir**, com tabelas intermediárias.

| Entidades Envolvidas     | Tabela Intermediária  | Explicação |
|--------------------------|------------------------|------------|
| `client` ↔ `artworks`    | `favorite_artworks`    | Um cliente pode favoritar várias obras, e uma obra pode ser favoritada por vários clientes. |

---

### Upload de Arquivos

A tabela `preview_image` armazena:
- Imagens enviadas pelo artista durante o processo de revisão.
- Campos como `blur_level` e `watermark_status` definem o tipo da prévia.
- O upload permite envio de múltiplas versões antes da aprovação final.

---

### AJAX

AJAX é utilizado para:
- Enviar e receber mensagens em tempo real.
- Atualizar o status de notificações sem recarregar a página.
- Melhorar a experiência do usuário com um sistema mais dinâmico.

---

### Tipos de Campos

| Tipo de Campo      | Onde é usado                            |
|--------------------|------------------------------------------|
| `text`             | Nome da obra, descrição, nome do usuário |
| `email`            | Login (`user.email`)                     |
| `password`         | Cadastro e login (`user.password_hash`)  |
| `date`             | Datas de pedido e entrega (`orders`)     |
| `file`             | Upload de imagens em `preview_image`     |
| `select`           | Métodos de pagamento, status do pedido   |
| `checkbox`         | Preferências futuras ou múltiplas seleções |
| `radio`            | Tipo do usuário (cliente, artista, admin)|

---

### Padronização

- Todas as tabelas usam nomes **em inglês e no singular**.
- Chaves primárias seguem o padrão `<tabela>_id`, como `user_id`, `order_id`.
- Chaves estrangeiras mantêm o mesmo nome da tabela referenciada.
- Enumerações padronizadas, como `status` de pedidos ou notificações.
