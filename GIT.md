http://rogerdudler.github.io/git-guide/index.pt_BR.html



### 1 - CONFIGURACAO INICIAL DO GIT
* ABRE O BASH

* CADASTRE SEU USUARIO
```
git config --global user.name "Danielle Falcao"
```

* CADASTRE SEU EMAIL

```
git config --global user.email "contato.danifalcao@gmail.com.br"
```


### - TROCAR O CAMINHO DOS ARQUIVOS NO GIT
* Va no icone do git bash
* clique em propriedades e altere o endereco "Iniciar em"


## 2 - Iniciando o GIT
//Inicie o comando na pasta do seu repositorio
```
git init
```

## 3 - Adicione os arquivos
```
git add nomearquivo.txt
git add *.txt
git add .
```

## 4 - Para saber os status
```
git status
```

## 5 - Enviar os arquivos para o repositório
```
git commit -m "entra a mensagem aqui"
```
//depois de adicionado vc tem que mandar os arquivos para o repositório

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