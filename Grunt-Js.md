https://www.youtube.com/watch?v=4oWPK4pdQwQ
http://www.felipefialho.com/blog/2013/grunt-voce-deveria-estar-usando/#.VO_jGvnF9Z8
https://www.youtube.com/watch?v=4oWPK4pdQwQ
https://www.youtube.com/watch?v=hV526sPtFoc
https://www.youtube.com/watch?v=Dr0tZjUUqyo
https://www.youtube.com/playlist?list=PLpP9FLMkNf55_LqrPuSUxcs84bMvQiPD8
https://www.youtube.com/playlist?list=PLluNWR0pkjQ9oLVgf3BgEycyVfN2UWyU-
https://www.youtube.com/playlist?list=PL-o2j1tR_sdfd_ElxyxI62a64ACWiR3Or
https://www.youtube.com/playlist?list=PLEDbaVSIL58OIafQDic0A_eeGnlsRjKI-

##Instalando
Por onde começar

O Grunt precisa do Node.JS e NPM. Então primeiro baixe e instale o Node.JS: http://nodejs.org/download/

Não tem segredo. Se você já tinha o Grunt instalado, remova-o com o comando abaixo no Terminal:

npm uninstall -g grunt
Se por acaso você não tiver permissão para desinstalar, provavelmente vai precisar usar o sudo:

sudo npm uninstall -g grunt
Após isso, instale o Grunt com o comando: 

npm install -g grunt-cli
 Agora você já tem o comando grunt disponível no seu terminal o/


Para instalar o Grunt CLI em nossa máquina, executamos os seguintes passos:

Instalação do Node: http://www.nodejs.org
Instalação do Grunt CLI: npm install -g grunt-cli (verifique se existe uma versão anterior do Grunt com o comando grunt v).

Importante: caso possua uma versão antiga do Grunt, recomenda-se que seja removida com o comando npm uninstall -g grunt antes de realizar uma nova instalação. É possível verificar se o Grunt está instalado na sua máquina com o comando grunt -v.

PROJETOS EXISTENTES

Para projetos com o Grunt já configurado, basta você navegar até a pasta onde está localizado o arquivo package.json e executar o comando npm install. Com isso, todas as suas dependências serão instaladas e você estará apto a rodar suas tarefas no Grunt.


NOVOS PROJETOS

Para novos projetos, serão executados os seguintes passos:

npm init
Configuração do arquivo package.json

Instalação do Grunt e das dependências
npm install grunt --save-dev

Configuração do arquivo Gruntfile.js

INSTALAÇÃO DAS DEPENDÊNCIAS DO GRUNT



