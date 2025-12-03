# 📰 Portal de Notícias Dinâmico

Este é um projeto desenvolvido como parte do curso de Programação Back-End (PBE) [ou o nome do seu curso] no [Nome da Instituição]. Ele consome uma API externa para exibir notícias em tempo real.

## ✨ Funcionalidades

- Exibição de manchetes atuais utilizando o serviço **NewsAPI**.
- Busca de notícias por termo.
- Design responsivo com estilização moderna usando EJS e CSS.

## 🛠️ Tecnologias Utilizadas

- **Node.js**: Ambiente de execução.
- **Express**: Framework para o servidor web.
- **EJS (Embedded JavaScript)**: Motor de visualização para gerar o HTML dinâmico.
- **Axios**: Cliente HTTP para fazer requisições à API.
- **Dotenv**: Para gerenciar variáveis de ambiente e manter a **API Key** segura.

## ⚙️ Como Rodar o Projeto Localmente

1.  **Clone o repositório:**

    ```bash
    git clone [LINK DO SEU REPOSITÓRIO NO GITHUB]
    cd portal-back-end
    ```

2.  **Instale as dependências:**

    ```bash
    npm install
    ```

3.  **Configure o ambiente:**
    Crie um arquivo chamado **`.env`** na raiz do projeto e adicione sua chave da NewsAPI e a porta:

    ```env
    API_KEY=SUA_CHAVE_AQUI
    PORT=3000
    ```

4.  **Inicie o servidor:**
    ```bash
    node app.js
    ```

O portal estará acessível em `http://localhost:3000`.

## 🧑‍💻 Autor

- Airam D' Avilla Costa
- https://airamdavilla.vercel.app/
