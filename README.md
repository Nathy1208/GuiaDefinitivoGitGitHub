# Guia Definitivo de Git e GitHub

# Criando um repositório

- 1º Passo: Instalar o Git (software de versionamento local)

- 2º Passoo: Configurar o Git - (usar terminal para configurar- cmd/Bash)
    - git config --global user.name "UserName"
    - git config --global user.email "meu@email.com"

- 3º Passo: Iniciar meu Versionamento dentro da pasta de projetos
    - git init (comando deve ser executado dentro da pasta do Projeto a ser versionado)

- 4º Passo: Criar um repositório Online (GitHub)
    - Criar na página do GitHub

- 5º Passo: Linkar meu repositório Local com meu Repositório Online (Git<-> GitHub)
    - git remote add origin  htttps://link.domeu.repositorio.git
    - git remote get-url origin (retorna o link do repositório online)
    - get remote set-url origin +link (modifica o link do repositório online)

- 6º Passo: Adicionar arquivos ao versionamento
    - git add +nomeArquivo
    - git add . (adicionar todos os arquivos da pasta do projeto)

- 7º Passo: criar o Commit (responsável pelo versionamento local)
    - git commit -m "Seu comentário para o versionamento"

- 8º Passo: Sincronização com o GitHub (Mandar para Nuvem)
    - git push -u irigin main

- 9º Passo: Clonando um Repositório do GitHub
    - git clone +LinkdoRepositórioOnline

- 10º Passo: Atualizar Arquivos locais com os da Nuvem 
    - git pull origin main

# Criando um Versionamento Colaborativo