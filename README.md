# Guia Definitivo sobre GIT e GITHUB

## Preparação Inicial de Versionamento

- 1° Passo - Instalar o GIT => Software e Versionamento
- 2° Passo - COnfigurar o GIT
    - git config --global user.name "MeuUsername"
    - git config --global user.email "meu@email.com"
- 3° Passo - Iniciar o Repositório dentro do Projeto (.git)
    - git init
- 4° Passo - Sinconizar o Git com o GITHUB
    - Criar um repositório no Github
    - git remote add origin "endereco do Repositório"
- 5° Passo - Adicionar Aquivos ao repositório local (GIT)
    - git add . ( vai adicionar todos os arquivos ao repositório)
- 6º Passo - Criar a Versão Local
    - git commit -m "meu texto"
- 7° Passo - Enviar para o GITHUB (nuvem)
    - git push -u origin main
- 8° Passo - Atualizar repositorio local com arquivos da nuvem
    - git pull
- 9º Passo - Clonar meu Repositório da Nuvem
    - git clone "endereço do Repositrio Online"