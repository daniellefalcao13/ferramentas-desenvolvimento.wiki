##Instalando
Por onde começar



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

2.Instalar o Grunt no seu projeto. 
No local do projeto rode o seguinte comando:

```
npm install grunt --save-dev

e não npm install -g grunt --save-dev que é globalmente
```

3.Crie o arquivo Gruntfile.js:

- A funcao "wrapper"
- As Configurações do projeto e das tarefas
- O carregamento dos plugins e das tarefas
- As suas tarefas customizadas

```
/*!
 * Nome do tema Gruntfile
 * http://url.com
 * Copyright 2013-2015 Empresa, Inc.
*/

module.exports = function (grunt) {
  'use strict';
};
```


O use strict é uma nova funcionalidade do ECMAScript 5, que basicamente permite-nos melhorar a qualidade do nosso código JavaScript, fazendo com que sejam lançadas excepções quando tentamos fazer algo que não deveríamos fazer, como, por exemplo, utilizar uma variável que não foi declarada, utilizar palavras reservadas no código, ou utilizar recursos da linguagem que já foram declarados obsoletos.

Sem habilitarmos o modo restrito (use strict), o código abaixo é executado sem lançar qualquer excepção.

```
module.exports = function (grunt) {
  'use strict';

  // Project configuration.
  grunt.initConfig({

    // Metadata.
    pkg: grunt.file.readJSON('package.json')
  });
};
```

Ela vai recebeir um objeto grunt com um metodo initConfig onde vai colocar as 
configurações do seu projeto e das tasks.

4.Agora vamos instalar os plugins

4.1.Grunt Contrib Connect
```
npm install grunt-contrib-connect --save-dev
```

Sempre que tiver contrib é que o plugin é criado pela comunidade do Grunt.

4.2.Tem que carregar o plugin e registrar as tarefas
```
//Carregando plugins
  grunt.loadNpmTasks('grunt-contrib-connect');

```
```
/*!
 * Nome do tema Gruntfile
 * http://url.com
 * Copyright 2013-2015 Empresa, Inc.
*/
/*!
 * Nome do tema Gruntfile
 * http://url.com
 * Copyright 2013-2015 Empresa, Inc.
*/

module.exports = function (grunt) {
  'use strict';

  // Project configuration.
  grunt.initConfig({

    // Metadata.
    pkg: grunt.file.readJSON('package.json'),

    //Carregando as tasks do plugin
    connect: {
      server: {
        options: {
          hostname: 'localhost',
          port: 9000,
          keepalive: true
        }
      }
    }
  });

  //Carregando plugins
  grunt.loadNpmTasks('grunt-contrib-connect');

  //Registrando os plugins
  grunt.registerTask('createserver', ['connect:server']);
};

```

5.Rodar o plugin
```
grunt connect
```
Agora você tem um servidor rodando.
Basta agora acessar


##Plugins 
[Plugins Grunt Js](http://gruntjs.com/plugins) 


###Grunt Contrib Compass
(https://github.com/gruntjs/grunt-contrib-compass)

É necessário que você tenha o Ruby, Compass e o Sass instalado na sua maquina.


###Verificar se existe o Grunt, Node e o NPM

(http://rubyinstaller.org/downloads/)
```
gem install compass
gem install sass
```
```
ruby -v

```


```
npm install grunt-contrib-compass --save-dev
```
```
grunt.loadNpmTasks('grunt-contrib-compass');
```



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


Também recomendamos estes plugins para o seu projeto.

| Plugin | Descrição | URL |
|--------|-----------|-----|
| **grunt-contrib-compress** | Comprimir arquivos e pastas | [https://github.com/gruntjs/grunt-contrib-compress](https://github.com/gruntjs/grunt-contrib-compress) |
| **grunt-exec**| Executar comandos de terminal | [https://github.com/jharding/grunt-exec](https://github.com/jharding/grunt-exec) |
| **grunt-autoshot** | Screenshots automáticas | [https://github.com/Ferrari/grunt-autoshot](https://github.com/Ferrari/grunt-autoshot) |
| **grunt-contrib-jshint** | Validação de scripts | [https://github.com/gruntjs/grunt-contrib-jshint](https://github.com/gruntjs/grunt-contrib-jshint) |
| **grunt-contrib-csslint** | Validação de stylesheets | [https://github.com/gruntjs/grunt-contrib-csslint](https://github.com/gruntjs/grunt-contrib-csslint) |
| **grunt-sass** | Pré-compilador de CSS (ultra-rápido) | [https://github.com/sindresorhus/grunt-sass](https://github.com/sindresorhus/grunt-sass) |


###INSTALAÇÃO DAS DEPENDÊNCIAS DO GRUNT


###Referências
https://www.playleets.com/watch/4oWPK4pdQwQ/devcast-automao-de-tarefas-com-gruntjs.html
https://www.youtube.com/watch?v=LnLywobBB5U
https://github.com/jrcryer/grunt-pagespeed
https://www.npmjs.com/package/grunt-pagespeed
http://www.hugobessa.com.br/posts/browsersync-browsers-sincronizados/
https://github.com/vitorbritto/skeleton/tree/master/template
https://github.com/mktvirtual/gruntfile/blob/master/Gruntfile.js
http://www.vitorbritto.com.br/blog/testes-sincronizados-entre-dispositivos-moveis/
https://www.youtube.com/watch?v=4oWPK4pdQwQ&utm_source=devfreecasts&utm_medium=medium&utm_campaign=DevFreeCasts
https://www.youtube.com/watch?v=bntNYzCrzvE
http://build-podcast.com/gruntjs/
http://www.devcasts.io/p/setting-up-grunt-to-build-an-emberjs-application/
http://adrianmejia.com/blog/2014/10/07/grunt-js-tutorial-from-beginner-to-ninja/
http://24ways.org/2013/grunt-is-not-weird-and-hard/
https://css-tricks.com/video-screencasts/130-first-moments-grunt/
https://www.youtube.com/watch?v=2a-VXuO5LzY
https://www.youtube.com/watch?v=NiRjkxMxWAQ
https://www.youtube.com/watch?v=4oWPK4pdQwQ
http://www.felipefialho.com/blog/2013/grunt-voce-deveria-estar-usando/#.VO_jGvnF9Z8
https://www.youtube.com/watch?v=4oWPK4pdQwQ
https://www.youtube.com/watch?v=hV526sPtFoc
http://adrianmejia.com/blog/2014/10/07/grunt-js-tutorial-from-beginner-to-ninja/
https://www.youtube.com/watch?v=Dr0tZjUUqyo
https://www.youtube.com/playlist?list=PLpP9FLMkNf55_LqrPuSUxcs84bMvQiPD8
https://www.youtube.com/playlist?list=PLluNWR0pkjQ9oLVgf3BgEycyVfN2UWyU-
https://www.youtube.com/playlist?list=PL-o2j1tR_sdfd_ElxyxI62a64ACWiR3Or
https://www.youtube.com/playlist?list=PLEDbaVSIL58OIafQDic0A_eeGnlsRjKI-