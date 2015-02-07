# Trabalhando com Bower


**1- Você tem que instalar o npm**

`npm install -g bower`


**2- Crie uma pasta no desktop**

`mkdir sc_bower`

**3- Acesse a pasta**

`cd sc_bower`


**4- Inicie o Bower**

`bower init`



**5- Coloque os dados iniciais**

`name: sc_bower
 version: 0.0.0
 description:
 main file: index.html
 keywords:
 authors: seunome
 license: MIT
 set currently installed components as dependenciaes? Yes //Ele esta perguntando se os componentes ja existentes sejam instalados como dependencias. Como o projeto é novo é Yes
 YES
 YES
 YES

`

**6- Confira se esta ok**
`ls`
* vai aparecer o arquivo bower.json


**7- Instalando o Jquery com o Bower**
`bower install jquery --save`

**8- Insatlando dependencias somente no ambiente dev**
`bower install phantom --save-dev`

**9- Instalando bootstrap**
`bower install bootstrap --save`

**10- Insatlando select2**
`bower install select2 --save`

**11- Instalando os componentes**
`bower install`



**Referência:**
[https://www.youtube.com/watch?v=10PezATvf4k](https://www.youtube.com/watch?v=10PezATvf4k)
[http://bower.io/](http://bower.io/)