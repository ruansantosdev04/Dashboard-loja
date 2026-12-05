# Dashboard Loja 🏪

Painel administrativo de uma loja, feito em **PHP** com **MySQL** e **Bootstrap 5**. O administrador entra pela tela de login e acessa, pela barra lateral, as áreas de clientes, produtos e pedidos, além de uma tela inicial com indicadores.

> 🚧 Projeto em desenvolvimento: a área de clientes já está ligada ao banco de dados; produtos, pedidos, login e perfil ainda estão na parte visual.

![Capa](https://github.com/user-attachments/assets/cd03f510-b715-465c-8697-a06fa7a5662f)

## ✨ Telas

| Tela | O que tem |
|------|-----------|
| **Login** | E-mail, senha e "Lembre-se de mim" |
| **Início** | Cards de indicadores (o total de clientes já vem do banco) |
| **Clientes** | Lista vinda do banco, cadastro de cliente e janelas de editar e excluir |
| **Produtos** | Tabela de produtos e formulário de cadastro |
| **Pedidos** | Tabela de pedidos e tela com os itens de cada pedido |
| **Perfil** | Edição dos dados do administrador, com prévia da foto |

## 🗂️ Banco de dados

Banco `dashboard` com 6 tabelas: `usuarios`, `produtos`, `categorias`, `pedidos`, `itensdopedido` e `adm`, ligadas por chaves estrangeiras.

![Estrutura](https://github.com/user-attachments/assets/c419d31e-c07d-4bd0-b669-bab8582e8e96)

## 🛠️ Tecnologias

- PHP 8 com PDO
- MySQL / MariaDB
- Bootstrap 5.3 e Bootstrap Icons
- HTML e CSS

## ▶️ Como rodar

1. Instale o [XAMPP](https://www.apachefriends.org/) (Apache + MySQL).
2. Copie a pasta do projeto para `htdocs`.
3. No phpMyAdmin, crie o banco `dashboard` e importe `BancoDeDados/dashboard.sql`.
4. Acesse `http://localhost/Dashboard-loja/`.

A conexão usa `root` sem senha (veja `Model/Conexao.php`).

## 📁 Estrutura

    ├── Login/  Home/  Cliente/  Produtos/  Pedidos/  Adm/   # páginas
    ├── components/        # barra lateral, barra de pesquisa e margem
    ├── Model/             # classes (Usuarios, Produtos...) e conexão PDO
    ├── Dao/               # acesso ao banco (insert, select, update, delete)
    ├── BancoDeDados/      # script SQL
    ├── css/  img/

## 📸 Telas

<img width="400" alt="10-perfil-adm" src="https://github.com/user-attachments/assets/c03db867-a7aa-45f9-9eed-d6ecdbc1ac79" />
<img width="400" alt="3-clientes" src="https://github.com/user-attachments/assets/6127c46d-4476-4ab6-b871-e6609f46ec98" />
<img width="400" alt="4-excluir-cliente" src="https://github.com/user-attachments/assets/6c5dca11-bdb8-46a0-8d80-9d96b84b163e" />
<img width="400" alt="5-adicionar-cliente" src="https://github.com/user-attachments/assets/eb87ad60-36b1-4b35-91c9-ca4625695415" />
<img width="400" alt="6-produtos" src="https://github.com/user-attachments/assets/394959b7-dd7e-4856-a29f-c143770fd7eb" />
<img width="400" alt="8-pedidos" src="https://github.com/user-attachments/assets/e1bd5174-d384-455a-85bd-f8df9d596ebd" />

## 💬 Sobre o projeto

Esse é um painel administrativo para uma loja, que estou fazendo em PHP com MySQL. A ideia é que o dono da loja entre com login e senha e tenha tudo num lugar só: os clientes cadastrados, os produtos com preço e estoque, os pedidos com o status de cada um e, na tela inicial, alguns números importantes, como o faturamento e quantos pedidos faltam entregar.

Por enquanto, a parte que está mais completa é a de clientes. Dá para cadastrar um cliente pelo formulário, e ele já aparece na lista, que vem direto do banco. A tela inicial também já mostra o total de clientes de verdade. As outras telas (produtos, pedidos, login e perfil) já estão desenhadas, com tabelas, formulários e janelas de confirmação, mas ainda falta ligar ao banco. Deixei até um arquivo `importante.txt` com os próximos passos, como fazer o editar e o excluir funcionarem.

O que mais aprendi aqui foi organizar o código em partes. Em vez de colocar SQL no meio do HTML, separei as classes que representam os dados, as classes que conversam com o banco e as páginas. A barra lateral e a barra de pesquisa também viraram componentes, que eu incluo em cada página.

### Tecnologias que usei

- **PHP:** a linguagem do back-end. Cada página é um arquivo `.php` que mistura HTML com trechos de PHP, por exemplo para percorrer a lista de clientes com `foreach` e mostrar cada um numa linha da tabela.

- **PDO:** a conexão com o banco fica numa classe `Conexao`, com um método estático `conectar()` que cria um objeto `PDO` e ativa o modo de erro com exceções. Todas as consultas usam `prepare` e `bindParam`, o que protege contra SQL injection.

- **Organização em Model e DAO:** na pasta `Model` ficam as classes que representam os dados, como `Usuarios`, com getters e setters. Na pasta `Dao` ficam as classes que conversam com o banco, como `UsuariosDao`, com os métodos `insert`, `selectAll`, `selectById`, `update`, `delete` e `getTotalClientes`.

- **Formulários e process.php:** o formulário de cadastro envia os dados por `POST` para o `process.php`. Lá, um `switch` olha o campo `acao` (`SALVAR`, `ATUALIZAR`, `DELETE`, `SELECTID`) e chama o método certo do DAO. Depois, o usuário volta para a lista com `header("Location: ...")`.

- **Sessões:** criei uma classe `Mensagem` que guarda avisos de sucesso ou erro em `$_SESSION`, para mostrar depois de um cadastro.

- **MySQL / MariaDB:** o banco `dashboard` tem 6 tabelas: `usuarios`, `produtos`, `categorias`, `pedidos`, `itensdopedido` e `adm`. Elas são ligadas por chaves estrangeiras: o pedido pertence a um cliente, cada item liga um pedido a um produto, e o produto tem uma categoria. O e-mail do cliente é único. Modelei e exportei tudo pelo phpMyAdmin.

- **Bootstrap 5 e Bootstrap Icons:** usei as classes de layout do Bootstrap (flex, grid e espaçamentos), as tabelas, o dropdown do perfil, os tooltips e os modais de editar e excluir. Os ícones do menu, dos botões e da logo são do Bootstrap Icons.

- **Componentes reaproveitados:** a barra lateral, a barra de pesquisa e a margem ficam na pasta `components` e entram em cada página com `include`, então qualquer mudança vale para o sistema todo.

- **HTML, CSS e JavaScript:** o CSS próprio cuida das cores (o verde da loja), dos cards da tela inicial e dos efeitos de hover. Um pouco de JavaScript ativa os tooltips e mostra a prévia da foto no perfil do administrador, usando `FileReader`.
