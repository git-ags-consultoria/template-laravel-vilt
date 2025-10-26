# Fluxo de Configuração do Projeto

Este guia contém todos os passos para configurar o ambiente de desenvolvimento.

---

### 🖥️ Pré-requisitos (macOS)
* Git
* Docker Desktop
* Zsh (padrão nos macOS modernos)

### 🪟 Pré-requisitos (Windows)
* Git
* WSL 2 (Executar `wsl --install` no PowerShell como Admin)
* Docker Desktop (Instalado com o backend WSL 2)
* Bash (padrão no WSL/Ubuntu)

---

### 🚀 Fluxo de Instalação do Projeto

> **Importante para Windows:** Todos os comandos a seguir devem ser executados de dentro do terminal **WSL 2** (ex: Ubuntu), não do PowerShell ou CMD.

1.  **Clone o repositório:**
    ```bash
    git clone [URL_DO_REPOSITÓRIO_GITHUB] nome-do-projeto
    ```

2.  **Entre na pasta:**
    ```bash
    cd nome-do-projeto
    ```

3.  **Copie o arquivo de ambiente:**
    ```bash
    cp .env.example .env
    ```

4.  **Ação Manual:**
    Abra o arquivo `.env` em um editor (como `nano .env` ou no VS Code/PhpStorm) e preencha a variável `DB_PASSWORD`.

5.  **Instale as dependências do Composer:**
    (Isso cria a pasta `vendor/` necessária para o próximo passo)
    ```bash
    docker run --rm -v "$(pwd):/app" -w /app composer/composer:latest install --ignore-platform-reqs
    ```

6.  **Crie o alias `sail` permanente:**
    (Execute o comando apropriado para seu sistema)

    * **Para macOS (ZSH):**
        ```bash
        echo "alias sail='[ -f sail ] && sh sail || sh vendor/bin/sail'" >> ~/.zshrc && source ~/.zshrc
        ```

    * **Para Windows (Bash/WSL):**
        ```bash
        echo "alias sail='[ -f sail ] && sh sail || sh vendor/bin/sail'" >> ~/.bashrc && source ~/.bashrc
        ```
    *Após este passo, feche e reabra seu terminal, ou continue na sessão atual, pois o `source` já ativou o alias.*

7.  **Construa os contêineres do Sail:**
    (Isso lerá o `.env` e instalará o Xdebug)
    ```bash
    sail build
    ```

8.  **Inicie os contêineres:**
    ```bash
    sail up -d
    ```

9.  **Gere a chave da aplicação:**
    ```bash
    sail artisan key:generate
    ```

10. **Rode as migrações do banco de dados:**
    ```bash
    sail artisan migrate
    ```

11. **Instale as dependências do front-end:**
    (Vue, Inertia, Tailwind)
    ```bash
    sail npm install
    ```

---

### 🏁 Para Começar a Desenvolver

1.  **Terminal 1 (Back-end):**
    (Se já estiver rodando com `-d`, este passo não é necessário)
    ```bash
    sail up
    ```

2.  **Terminal 2 (Front-end):**
    (Para compilação em tempo real com Vite)
    ```bash
    sail npm run dev
    ```

**O ambiente está pronto. Acesse `http://localhost`.**
