##Instalando
Por onde começar

###Verificar se existe o Grunt, Node e o NPM
```
npm --version
```
```
grunt --version
```
```
node --version
```

O Grunt precisa do Node.JS e NPM. Então primeiro baixe e instale o Node.JS: 

[Node Js](http://nodejs.org/download/) 

Não tem segredo. Se você já tinha o Grunt instalado, remova-o com o comando abaixo no Terminal:

```
npm uninstall -g grunt
```

Verifique se existe uma versão anterior do Grunt com o comando:

```
grunt v

```


Se por acaso você não tiver permissão para desinstalar, provavelmente vai precisar usar o sudo:

```
sudo npm uninstall -g grunt
```

Após isso, instale o Grunt com o comando: 

```
npm install -g grunt-cli
```
ou

```
sudo npm install -g grunt-cli
```

Porém o grunt-cli não instala o grunt em si, o que o grunt-cli faz é rodar a versão do grunt que esta instalada no seu projeto, o que permite que você tenha varias versões do grunt instaladas na mesma máquina simultanemamente.




Para usar o grunt nós precisamos de 2 arquivos básicos:
O package.json e o Gruntfile.js(ou .coffee) e ambos devem ficar na pasta raiz do projeto.

1.Cria o arquivo na pasta do projeto package.json ou
```
npm init
```
```

{
  "name": "hangout-grunt",
  "version": "1.0.0",
  "description": "Descricao",
  "main": "index.html",
  "scripts": {
    "test": "grunt spec"
  },
  "author": "danielle",
  "license": "BSD-2-Clause"
}
```

2. Instalar o Grunt no seu projeto. 
No local do projeto rode o seguinte comando:

```
npm install grunt --save-dev

e não npm install -g grunt --save-dev que é globalmente
```

3.Criar o Gruntfile.js:


Agora você já tem o comando grunt disponível no seu terminal o/



##PROJETOS EXISTENTES

Para projetos com o Grunt já configurado, basta você navegar até a pasta onde está localizado o arquivo package.json e executar o comando npm install. Com isso, todas as suas dependências serão instaladas e você estará apto a rodar suas tarefas no Grunt.


##NOVOS PROJETOS

Para novos projetos, serão executados os seguintes passos:

```
npm init
```

1.Configuração do arquivo package.json
2.Instalação do Grunt e das dependências
```
npm install grunt --save-dev
```

3.Configuração do arquivo Gruntfile.js


###INSTALAÇÃO DAS DEPENDÊNCIAS DO GRUNT


###Referências
https://www.youtube.com/watch?v=4oWPK4pdQwQ
http://www.felipefialho.com/blog/2013/grunt-voce-deveria-estar-usando/#.VO_jGvnF9Z8
https://www.youtube.com/watch?v=4oWPK4pdQwQ
https://www.youtube.com/watch?v=hV526sPtFoc
https://www.youtube.com/watch?v=Dr0tZjUUqyo
https://www.youtube.com/playlist?list=PLpP9FLMkNf55_LqrPuSUxcs84bMvQiPD8
https://www.youtube.com/playlist?list=PLluNWR0pkjQ9oLVgf3BgEycyVfN2UWyU-
https://www.youtube.com/playlist?list=PL-o2j1tR_sdfd_ElxyxI62a64ACWiR3Or
https://www.youtube.com/playlist?list=PLEDbaVSIL58OIafQDic0A_eeGnlsRjKI-