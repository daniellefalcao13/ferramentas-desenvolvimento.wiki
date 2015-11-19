# Variaveis
# Tipos de Dados
# Operadores
# Funções
## A função parseInt() e parseFloat()
## Função escape() e unescape() 
## A função isNaN()
## Funções criadas pelo usuário

## Exercício
Faça um programa que 4 valores, calcule o quadrado de cada um, some todos os resultados e mostre o resultado final.
```
var num1, num2, num3, num4, num5;
		function soma(num1, num2, num3, num4, num5)
		{
			var resultado = (num1*num1) + (num2*num2) + (num3*num3) + (num4*num4) + (num5*num5);
			alert(resultado);
		}
		soma(2,2,1,1,1)


var numbers = [ 2, 2, 2 ];
		var i, len;
		for(i=0, len=numbers.length; i<len; i++)
		{
			var count = numbers[i] * numbers[i];
			
			count += count;
			var resultado = count;
			alert(resultado);
		}

```

Faça um algoritmo que leia 4 notas e informe a média deles.
```
aqui
```

Faça um programa para calcular o estoque médio de uma peça, sendo informado o estoque mínimo e o estoque máximo.
```
aqui
```

Construa um algoritmo com uma função que leia a cotação do dólar, leia os valores em dólar, converta esse valor para real e mostre o resultado.
```
aqui
```

Construa um algoritmo para pagamento de comissão de vendedores de peças, levando em consideração que sua comissão será de 5% do total da venda e que você tem os seguintes dados: preço unitário da peça e quantidade vendida.
```
aqui
```

# Expressões Condicionais – estruturas de teste
## if... else

# Expressões Seletoras
## switch

## Exercício
João comprou um computador para controlar o rendimento diário de seu trabalho. Toda vez que ele traz um peso de peixes maior que o estabelecido pelo regulamento de pesca do Estado (50 quilos), ele deve pagar uma multa de R$ 4,00 por quilo excedente. João precisa que você faça um programa que leia o peso do peixe e verifique se há excesso. Se houver, exibir o valor de excesso e o valor total da multa que João deverá pagar. Caso contrário, exibir apenas a quantidade de quilos pescados.
```
aqui
```

Elabore um programa que leia o código e o número de horas trabalhadas de um operário. Após, calcule o salário sabendo-se que ele ganha R$ 10,00 por hora. Quando o número de horas excederem a 50, calcule o excesso de pagamento. O valor da hora excedente é de R$ 20,00. Deve ser exibido no final do programa o salário total e o valor excedente.
```
aqui
```

Faça uma função que verifique se o numero é par ou impar. Mostre a mensagem no final.
```
aqui
```

Faça um programa com funções que calcule o peso ideal homens: 72,7 * Altura – 58. Mulheres: 62,1 * altura -44,7. Informe no final se a pessoa está com o peso ideal, se precisa emagrecer quando estiver 3kg acima do ideal ou se precisa engordar quando estiver com 3kg abaixo do peso ideal.
```
aqui
```

Elabore um programa que, dada a idade de um nadador, classifique-o em uma das seguintes categorias, sabendo que crianças com idade inferior a 5 anos ainda não podem competir oficialmente:
. Infantil A: 5 a 7 anos
. Infantil B: 8 a 11 anos
. Juvenil A: 12 a 13 anos
. Juvenil B: 14 a 17 anos
. Adultos: Maiores de 18 anos
```
aqui
```

# Expressões de Loop - Estruturas de repetição
## While
## Do While
## For
## Exercício
Faça um programa que leia as notas finais dos alunos de uma disciplina, calcule e informe a média da turma e informe o aluno com a nota maior.
```
aqui
```

Escreva um programa que leia o nome, sexo, altura e peso de um grupo de 3 pessoas e informe:
 Nome do homem mais pesado
 Média de altura das mulheres
```
aqui

```

Leia dois números (inicial e final) e mostre os números pares deste intervalo. Além disso, deve mostrar também quantos são e qual é a soma desses números
```
aqui

```

Crie um programa que leia vários números (quantos o usuário quiser). Após mostre os números pares desses números e multiplique por 2 mostrando também o resultado.
```
aqui

```


# Seletores

## Seletores de classe

JavaScript não tinha método nativo ``` className ``` para pegar elementos com classes até recentemente, o que dificultou sua popularidade desde o início. Classes são as melhores para o desenvolvimento HTML/CSS, mas não foram bem suportadas com JavaScript nativo. Até agora.

Dê uma olhada nas opções:

```

// jQuery
$('.myClass');
 
// JavaScript
document.getElementsByClassName('myClass');

```

Isso retorna um NodeList. Um Nó é um termo JavaScript para o elemento ```Object``` e um ```NodeList``` é uma lista ordenada de Nós.

A diferença entre jQuery e JavaScript nativo quando usando seletores como esses, é que eles retornam um NodeList e, então, você tem que lidar com ele. jQuery cuida de tudo isso para você, encobrindo o que realmente está acontecendo; mas é muito importante saber o que está acontecendo.



## Seletores de ID

O mais fácil do pacote:

```

// jQuery
$('#myID');
 
// JavaScript
document.getElementById('myID');

```

Retorna um Nó simples.



## Tags
Tão fácil quanto o seletor de ID, o seletor de tag também retorna um NodeList:

```
// jQuery
$('div');
 
// JavaScript
document.getElementsByTagName('div');
```


## querySelector/querySelectorAll


Quando entramos em querySelector, as coisas começam a esquentar. Se não fosse pela jQuery, querySelector poderia hoje não existir em JavaScript e ser tão rápido e/ou tão eficiente quanto o é e, por isso, temos muito o que agradecer à jQuery!

A mágica por trás de querySelector é impressionante, é uma ferramenta nativa multiuso que pode ser usada em vários casos – e isso é JavaScript puro. Existem dois tipos de querySelector: o primeiro que é document.querySelector() retorna o primeiro Nó do NodeList, independentemente de quantos Objetos-Nó possam ser encontrados; o segundo é document.querySelectorAll(), que retorna um NodeList toda vez.

Veja alguns exemplos (leia os comentários para entender melhor):


```
/*
 * Classes
 */
// Pega o primeiro nome de classe .myClass
document.querySelector('.myClass');
 
// Retorna um NodeList com todas instâncias de .myClass
document.querySelectorAll('.myClass');
 
/*
 * ID
 */
// Pega o ID myID
document.querySelector('#myID');
 
/*
 * Tags
 */
// Retorna um NodeList com todas instâncias de 'div'
document.querySelectorAll('div');


```


``` querySelectorAll ``` é poderoso, e, definitivamente, o futuro. Ele também suporta seletores mais complicados:


```

// Pega o último Nó de lista de .someList
document.querySelector('ul.someList li:last-child');
 
// Pega algum atributo data-*
document.querySelectorAll('[data-toggle]');

```


Também é possível criar uma função wrapper inteligente para isso, para evitar de ficar digitando ``` document.querySelectorAll() ``` toda vez:


```
var _ = function( elem ) {
    return document.querySelectorAll( elem );
}
// Uso
var myClass = _('.myClass');

```


Também é possível usar o símbolo $ em vez de um sublinhado, isso é com você. Não é o ideal começar uma expressão de função com um sublinhado, mas isso foi para mostrar que também é possível e aceito.

IE8 suporta seletores CSS2 para querySelector, mas, idealmente, você deve usar nomes de classes eficientes e seletores mínimos.


## Manipulação de classe

É possível estender JavaScript usando um método de herança por prototipagem, que é o que jQuery faz nos bastidores. HTML5, porém, é o futuro, e está crescendo enquanto navegadores antigos estão rapidamente diminuindo. É hora de começar a usar métodos nativos de JavaScript para classes, como o novo recurso de HTML5 classList. Vamos a algumas comparações com jQuery.


### Adicionar classe

Adicionar uma classe é fácil com jQuery, ela faz tudo para você, cuidando do array de NodeList também.

```
// jQuery
$('div').addClass('myClass');
 
// JavaScript
var div = document.querySelector('div');
div.classList.add('myClass');
```

### Remover classe
Assim como o exemplo anterior, super simples:

```
// jQuery
$('div').removeClass('myClass');
 
// JavaScript
var div = document.querySelector('div');
div.classList.remove('myClass');

```


### Alternar classe

Alternar é algo realmente importante para a linguagem e, muitas vezes, difícil de fazer através de métodos prototype. Felizmente, aqui está:

```
// jQuery
$('div').toggleClass('myClass');
 
// JavaScript
var div = document.querySelector('div');
div.classList.toggle('myClass');

```


## Arrays

Agora vamos entrar num dos aspectos mais avançados de JavaScript: Arrays. Arrays são usados ​​para armazenar valores dentro de uma variável, tal como:

```
var myArray = ['one', 'two', 'three', 'four'];
```


jQuery torna isso muito fácil com o método ``` $.each(); ``` método este que esconde um pouco do trabalho sujo e torna as coisas fáceis. JavaScript começou com nenhuma funcionalidade embutida para iterar em arrays, por isso estamos acostumados a trabalhar manualmente os itens no array usando a propriedade length e iterar sobre cada item, de forma incremental, dentro de um loop for:

```
var myArray = ['one', 'two', 'three', 'four']
for ( var i = 0; i < myArray.length; i++ ) {
    // ...
}
```

Recentemente aconteceu um upgrade e surgiu o método forEach, que é mais lento que o mostrado acima, mas provê funcionalidade de callback similar à $.each() de jQuery:

```

// Usando o array no início...
['one', 'two', 'three', 'four'].forEach(function(){
    // ...
});
 
// Ou algo mais "oldschool" com a declaração da variável
var myArray = ['one', 'two', 'three', 'four'];
myArray.forEach(function(){
    // ...
});

```


Olhando para o lado do jQuery das coisas, aqui está uma rápida comparação dos dois:

```
// jQuery
var myArray = ['one', 'two', 'three', 'four']
$.each( myArray, function ( index, value ) {
    console.log(value);
});
 
// JavaScript
var myArray = ['one', 'two', 'three', 'four']
for ( var i = 0; i < myArray.length; i++ ) {
    var value = myArray[i];
    console.log( value );
}
```


## Looping em NodeList

Uma grande diferença em relação à jQuery é o fato de que, em JavaScript puro, precisamos gerar um loop usando ``` getElementsByClassName() ``` ou  ``` querySelectorAll() ```. Por exemplo, em jQuery, quer seja em uma classe ou num ``` NodeList ```, o código é idêntico! O mesmo não acontece com JavaScript nativo. Por exemplo, para adicionar uma classe em ambos (note a diferença nos últimos dois métodos JavaScript):

```
// jQuery
var someElem = $('.someElem');
someElem.addClass('myClass');
 
// JavaScript: adiciona a classe à somente o primeiro Nó
var someElem = document.querySelector('.someElem');
someElem.classList.add('myClass');
 
// JavaScript: adiciona a classe a todos os Nós do NodeList
var someElem = document.querySelectorAll('.someElem');
for ( var i = 0; i < someElem.length; i++ ) {
    someElem[i].classList.add('myClass');
}
```

Então, qual a diferença aqui? Recebemos um NodeList retornado e, portanto, é preciso iterar neste para aplicar uma nova classe a cada Nó. Muito simples e faz sentido. Este é o tipo de coisas avançadas jQuery cuida para nós. A coisa com JavaScript é que ele é muito assustador no começo, mas, uma vez que você começou, é viciante e é imperativo saber o que está acontecendo “por debaixo dos panos”, como diz o ditado.


## Attributos, setting, getting e remoção

JavaScript oferece métodos melhores e mais descritivos (mas um pouco mais longos na contagem de caracteres) para lidar com atributos. Veja as diferenças.

### Atributos set

Em jQuery, a convenção de nomenclatura não é tão boa como em JS nativo, como o attr(), que pode fazer o callback de um valor, bem como o definir, de forma que é inteligente, mas, para quem quer aprender isso, pode causar alguma confusão. Vejamos como podemos definir atributos em ambos:

```
// jQuery
$('.myClass').attr('disabled', true);
 
// JavaScript
document.querySelector('.myClass').setAttribute('disabled', true);

```


### Remover atributos

Remover atributos também é fácil: 


```
// jQuery
$('.myClass').removeAttr('disabled');
 
// JavaScript
document.querySelector('.myClass').removeAttribute('disabled');

```


### Atributos get

É assim que se mostra o valor de atributo no Console:

```
// jQuery
console.log($('.myClass').attr('title'));
 
// JavaScript
console.log(document.querySelector('.myClass').getAttribute('title'));
```



### Atributos data-*

Atributos HTML5 data-* são, provavelmente, uma das melhores adições para a especificação HTML. jQuery possui .data(). Veja a comparação:

```
<div class="myElem" data-username="Todd"></div>
 
<script>
// jQuery
console.log($('.myElem').data('username')); // Logs 'Todd'
 
// JavaScript: usa o método getAttribute
console.log(document.querySelector('.myElem').getAttribute('data-username'));
</script>
```

HTML5 introduz a API do conjunto de dados (dataset), que não tem suporte tão ruim; mas, para o uso mais intenso de data(), é recomendado, por enquanto, o uso de jQuery, já que funciona em todos os navegadores, mesmo nos legados.

Um outro excelente artigo a respeito de dataset API e o que é possível fazer usando vanilla JS é o “The element.dataset API“, que, realmente, vale a pena a leitura!



## Análise (parsing) de JSON

Há truques possíveis de serem feitos para o parsing de JSON e criação de objetos com o puro e simples JavaScript. É praticamente a mesma coisa! Considere o exemplo de pegar um atributo customizado data-* para um JSON e o “analisar” (fazer o parsing) para, em seguida, fazer um hook para este mesmo objeto:


```
<div class="myElem" data-user='{ "name" : "Todd", "id" : "01282183" }'></div>
 
<script>
// jQuery
var myElem = $('.myElem').data('user'); // Pega o JSON
var myJSON = $.parseJSON(myElem); // Parsing da string no objeto JSON
console.log(myJSON.name); // Objeto JSON, retorna 'Todd'
console.log(myJSON.id); // Objeto JSON, retorna '01282183'
 
// JavaScript
var myElem = document.querySelector('.myElem').getAttribute('data-user');
var myJSON = JSON.parse(myElem);
console.log(myJSON.name); // Objeto JSON, retorna 'Todd'
console.log(myJSON.id); // Objeto JSON, retorna '01282183'
</script>

```


## Eventos

Eventos desempenham um papel enorme em JavaScript e tem tido uma má reputação no passado devido a problemas de compatibilidade entre navegadores. Um evento simples de clique em jQuery se parece com:

```
$(elem).click(function (){
    // ...
});
```

Ou, para usar o que existe de mais atual e é recomendado:
```
$(elem).on('click', function (){
    // ...
});
```


Sendo possível, também, encadear os eventos:

```
$(elem).on('click focus keyup', function (){
    // ...
});

```



Isso vincula alguns eventos à função. Qualquer um deles vai executá-la. Sem mencionar que você pode facilmente retirar ou acrescentar algum outro.

Há, também, a delegação de eventos com elementos JavaScript criados dinamicamente:

```
$(parent).on('click', elem, function (){
    // ...
});

```

Isso captura o evento DOM através de um evento-pai ouvinte (parent event listener), tal como explicado no artigo sobre como otimizar códigos jQuery e aumentar a performance do front-end. ( http://desenvolvimentoparaweb.com/jquery/otimizar-codigos-jquery-aumentar-performance-front-end/ )


Voltando à comparação entre jQuery e JS nativo, aqui estão alguns exemplos de manipuladores de eventos (event handlers):


```

/*
 * Click
 */
// jQuery
$(elem).on('click', function() {...});
 
// JavaScript
document.querySelector(elem).onclick = function() {...}
 
/*
 * Submit
 */
// jQuery
$(elem).on('submit', function() {...});
 
// JavaScript
document.querySelector(elem).onsubmit = function() {...}
 
/*
 * Change
 */
// jQuery
$(elem).on('change', function() {...});
 
// JavaScript
document.querySelector(elem).onchange = function() {...}

```


Mas há um problema com os manipuladores de eventos de JavaScript, e você pode culpar a Micro$oft por seu attachEvent: foi decidido implementar sua própria rota não-padrão e usar attachEvent quando todos os outros navegadores estavam usando addEventListener…

Felizmente, existe um script com uma solução simples, fornecida pelo próprio John Resig, que resolve esse problema para nós.  ( http://ejohn.org/projects/flexible-javascript-events/ )


## Manipulação de CSS

CSS é, reconhecidamente, mais agradável nos métodos de objeto jQuery; de qualquer maneira, veja a implementação nativa disso com JavaScript, que é muito similar e vale a pena conhecer:

```
// jQuery
$(elem).css({
    'background' : '#F60',
    'color'      : '#FFF'
});
 
// JavaScript
var elem = document.querySelector(elem);
 
elem.style.background = '#F60';
elem.style.color      = '#FFF';

```

Os “ganchos” (hooks) acima em com JS nativo permitem definir vários estilos com facilidade.


## Função “Document Ready”

jQuery já vem com um manipulador “DOM ready”, em que é possível executar com segurança todas as funções sabendo que a árvore DOM está totalmente preenchida e qualquer manipulação feita irá funcionar e não retornar undefined.

À medida que avançamos em direção a um futuro de tecnologia surpreendente, os navegadores agora disparam seu próprio manipulador “DOM ready”; em navegadores modernos, é o evento DOMContentLoaded (já mostrado em “Como loading de JavaScript funciona: DOMContentLoaded e OnLoad“), que pode ser disparado assim:
( http://desenvolvimentoparaweb.com/javascript/como-loading-de-javascript-funciona-domcontentloaded-e-onload/ )

```
document.addEventListener('DOMContentLoaded', function() {
    // DOM pronto!
}, false);

```