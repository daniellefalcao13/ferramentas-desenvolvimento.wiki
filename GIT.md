
### 1 - CONFIGURAÇÃO INICIAL DO GIT
* ABRE O BASH

* CADASTRE SEU USUARIO
```
git config --global user.name "Danielle Falcao"
```

* CADASTRE SEU EMAIL

```
git config --global user.email "contato@gmail.com.br"
```


### - TROCAR O CAMINHO DOS ARQUIVOS NO GIT
* Va no icone do git bash
* clique em propriedades e altere o endereco "Iniciar em"


## 2 - criando um novo repositório
//Inicie o comando na pasta do seu repositório
```
git init
```

## 3 - Adicione os arquivos
```
git add nomearquivo.txt
git add *.txt
git add .
```
```
$ git add *.c
$ git add README
$ git commit -m 'initial project version'
```


## 4 - Para saber os status
```
git status
```

## 5 - Enviar os arquivos para o repositório
```
git commit -m "entra a mensagem aqui"
git push origin master
```
//depois de adicionado vc tem que mandar os arquivos para o repositório

Altere master para qualquer ramo (branch) desejado, enviando suas alterações para ele. 

Se você não clonou um repositório existente e quer conectar seu repositório a um servidor remoto, você deve adicioná-lo com
```
git remote add origin <servidor>
```
Agora você é capaz de enviar suas alterações para o servidor remoto selecionado.




## 6 - Colocar um arquivo que você não quer ter as versões controladas
//readme.txt

//Crie um arquivo chamado ```.gitignore ``` e dentro dele você coloca o nome dos arquivos ou pastas 

## 7 - Add e Commit juntos
git commit -a -m "entra mensagem aqui"

## 8 - Consultar as alteracoes que voce fez nos arquivos
```
git diff
git diff --staged
```

## 9 - Para ver as alteracoes que foi feito no repositorio
```
git log
git log -p  //você ver todos os commit em ordem cronológica 
git log -p - 1  //traz somente 1 commit
git log --pretty=oneline  //serve para mostrar codigo de cada comit e a mensagem deste commit
```

## 10 - Sair do END

//basta digitar comando Q
```
q
```

## 11 - Para acessar a interface do git
```
gitk
```


## 12 - Editar o commit enviado, não cria um novo commit
```
git commit --amend -m "Editar o commit enviado"
```

## 13 - Remover o arquivo da Stage Area
```
git reset HEAD novo.php

```
// isto serve para quando você adicionou um arquivo mas como este arquivo é de teste voce nao quer dar


## 14 - Reverter o arquivo para o status original do commit
```
git checkout -- novo.php

```
//você pode alterar o arquivo, mas se quiser voltar para o status do commit atual é só dar este comando

## 15 - Para deletar um arquivo
```
git rm novo.php

```

## 16 - Para ver se existe uma tag
```
git tag

```

## 17 - Criar Git Tag
```
git tag -a v1.0 -m "versao 1.0"

```

## 18 - Selecionar texto
```
1- vai no icone do lado esquerdo
2- editar e selecionar
3- seleciona o texto
4- aperta enter para copiar
5- depois aperta ctrl insert
```


## 19 - Criar uma tag de um  commit
```
git tag -a v-.0 0909098786878979898989809808057567565657657578 -m "versao 0.0"

```
//voce dar o git log para pegar o numero da versao e depois seleciona o numero e cola

## 20 - Para mostrar a tag criada
```
git show v0.0

```

## 21 - Colocar os arquivos de uma determinada tag no seu terminal
```
git checkout v1.0

```
//no seu editor sublime vai trocar os arquivos

```
git checkout master

```
//para voltar para o padrao versao master do sistema


## 22 - Deletar uma tag

```
git tag -d v1.0

```

## 23 - Deletar uma tag

```
git tag -d v1.0

```


## 24 - Criar uma branch

```
git branch nomebranch

```
//faz transicao para a branch
```
git checkout nomebranch

```

//para  criar e colocar os arquivos na determinada branch
```
git checkout -b nomebranch
git add .
git commit -m "arquivo para testes da parte2"

```


## 25 - Para voce mescar as alteracoes da branch com o master
//voce no ambiente master da este commit
```
git checkout master
git merge --no-ff nomebranch
git push origin master:parte2

//A opção –no-ff é utilizada para forçar a criação de um commit, sem ela o merge não cria commit e fica mais difícil recuperar o código anterior.
git merge --no-ff nomebranch 


```

//git push origin master:parte2

O formato é o seguinte git push repositorioRemoto nomeLocalDoBranch:nomeRemotoDoBranch, assim dá para enviar com um nome diferente se quiser.



```
git branch -d nomebranch

```
//voce pode deletar depois a branch de teste apos finalizar


## 26 - Atualizar repositório local
```
$ git pull
```

## 26.1 - Atualizar repositório local colocando os comitts atras do ambiente local
```
$ git pull --rebase
```

## 27 - Remover arquivos excluídos
```
git add -u
```


## 28 -Limpar a tela
```
Clear
```
## 28-1 -Sair editor de texto 
```
Para salvar e sair
:wq

Para sair somente
:q!
```

## 29 - Sair
```
exit
```

## 30 - Sair de um comando, como quando usa o git log por exemplo
```
q
```
## Ver os logs
```
git log --oneline 
git log --oneline --graph --decorate --all
```

## Clonar o projeto e pegar as pastas internas
```
git clone linkdoprojeto nomedapastavisivel --recursive
```

## Git Stash
```
git stash

Puxa o último e aplica
git stash apply
```

## Git branch -vv

## Submodulos 
```
Quando tiver submodulo no projeto tem que inicializar e depois dar update
git submodule init
git submodule update
```
## Grunt
```
Quando você precisar forçar uma tarefa.
Se o grunt parar numa tarefa, ele continua mesmo assim.
grunt --force
```
```
1 Criar um branch a partir de DEV no Bitbucket  - dentro de dev - git checkout -b <nome da branch> 
2 git submodule init
2.1 git submodule update se for clonar coloca  git clone <repositorio> --recursive
3 git fetch 
4 git checkout dev 
5 git checkout -b feature/2015_branch origin/feature/2015_branch
5 git checkout <nome do branch remoto>
6 git add .
7 git commit -m "dfsdf"
8 git push origin feature/2015_branch 
9 vai no bitbucket e create pull request a partir de DEV
10 git branch -a git 
git fetch -p
```
```
Deleted Local Branch
$ git branch -D bugfix

```

### Referências
[http://git-scm.com/docs](http://git-scm.com/docs)

[http://git-scm.com/book/pt-br/v1/Primeiros-passos](http://git-scm.com/book/pt-br/v1/Primeiros-passos)

[https://www.atlassian.com/git/tutorials/comparing-workflows/centralized-workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/centralized-workflow)

[http://rogerdudler.github.io/git-guide/index.pt_BR.html](http://rogerdudler.github.io/git-guide/index.pt_BR.html)

[http://mariomoraesneto.blogspot.com.br/2012/11/git-dicas-basicas-e-praticas.html](http://mariomoraesneto.blogspot.com.br/2012/11/git-dicas-basicas-e-praticas.html)