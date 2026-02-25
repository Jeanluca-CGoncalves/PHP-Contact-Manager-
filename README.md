# 🗃️ PHP Contact Manager
### Programação Web II | Engenharia de Computação

Este projeto é uma aplicação web completa (CRUD) desenvolvida para a gestão de uma agenda de contatos personalizada. O sistema conta com um robusto módulo de autenticação, garantindo que cada usuário tenha acesso exclusivo aos seus próprios dados, com foco em segurança e responsividade.

## 🎯 Funcionalidades

* **Sistema de Autenticação:** Cadastro de novos usuários e login seguro com gerenciamento de sessões PHP.
* **Gestão de Contatos (CRUD):** * **Create:** Adição de novos contatos com validação.
    * **Read:** Listagem organizada dos contatos cadastrados pelo usuário logado.
    * **Update:** Edição de informações existentes (Nome, Telefone, E-mail, Endereço e Observações).
    * **Delete:** Remoção de contatos com confirmação.
* **Interface Responsiva:** Layout adaptável para dispositivos móveis e desktops utilizando **Bootstrap**.
* **Identidade Visual:** Logo personalizada integrada ao cabeçalho do sistema.

## 🛠️ Tecnologias Utilizadas

* **Linguagem:** PHP 8.x
* **Banco de Dados:** MySQL
* **Front-end:** HTML5, CSS3, JavaScript e Bootstrap
* **Hospedagem:** 000Webhost

## 🔒 Segurança Implementada

* **Hash de Senhas:** Armazenamento de senhas utilizando algoritmos de hashing para proteção contra vazamentos.
* **Proteção de Rotas:** Verificação de sessões ativas em todas as páginas internas para impedir acesso via URL não autorizada.
* **Validação de Dados:** Filtros de entrada tanto no front-end (HTML5) quanto no back-end (PHP).

## 🚀 Como Executar o Projeto Localmente

1.  **Clone o repositório:**
    ```bash
    git clone [https://github.com/Jeanluca-CGoncalves/PHP-Contact-Manager-.git](https://github.com/Jeanluca-CGoncalves/PHP-Contact-Manager-.git)
    ```
2.  **Configure o Banco de Dados:**
    * Importe o arquivo `database.sql` (ou o dump fornecido) no seu PHPMyAdmin.
    * Certifique-se de que as credenciais no arquivo de conexão (`conexao.php` ou equivalente) correspondam ao seu ambiente local.
3.  **Inicie o Servidor:**
    * Mova a pasta para o diretório do seu servidor local (ex: `htdocs` no XAMPP).
    * Acesse `localhost/PHP-Contact-Manager-` no seu navegador.


## 👨‍💻 Desenvolvedor
* **Jeanluca Gonçalves** - Engenharia de Computação (IFSULDEMINAS)
