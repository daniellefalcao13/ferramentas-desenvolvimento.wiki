##Iniciando com o SASS

1-Verificar se você tem o Sass instalado
```
sass --version
```

2-Cria seu arquivo .scss.
No diretório rode o comando. 
```
sass --watch .
```

###Header + Modernizr
(http://modernizr.com/downloads/modernizr-latest.js)

```
<!DOCTYPE html>
<html lang="pt">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">

  <title>My project</title>

  <link rel="stylesheet" href="main.css">
  <script src="http://modernizr.com/downloads/modernizr-latest.js" type="text/javascript"></script>
</head>

<body>
```


##CSS Extensions


```
#main p {
  color: #00ff00;
  width: 97%;

  .redbox {
    background-color: #ff0000;
    color: #000000;
  }
}
```

is compiled to:
```
#main p {
  color: #00ff00;
  width: 97%; }
  #main p .redbox {
    background-color: #ff0000;
    color: #000000; }
```


##Referencing Parent Selectors: &

```
a {
  font-weight: bold;
  text-decoration: none;
  &:hover { text-decoration: underline; }
  body.firefox & { font-weight: normal; }
}
```
is compiled to:

```
a {
  font-weight: bold;
  text-decoration: none; }
  a:hover {
    text-decoration: underline; }
  body.firefox a {
    font-weight: normal; }
```

```
#main {
  color: black;
  &-sidebar { border: 1px solid; }
}
```

is compiled to:

```
#main {
  color: black; }
  #main-sidebar {
    border: 1px solid; }
```

##Nested Properties
```
.funky {
  font: {
    family: fantasy;
    size: 30em;
    weight: bold;
  }
}
```

is compiled to:

```
.funky {
  font-family: fantasy;
  font-size: 30em;
  font-weight: bold; }
```

The property namespace itself can also have a value. For example:
```
.funky {
  font: 20px/24px fantasy {
    weight: bold;
  }
}
```

is compiled to:
```
.funky {
  font: 20px/24px fantasy;
    font-weight: bold;
}
```

##Variables
```
$primary-color: #ccc;
$margin: 5px;

.blog{
   background: $primary-color;
   margin: $margin $margin $margin $margin;
}

ou 

.blog{
   background: $primary-color;
   margin: $margin * 1.5;
}
```

##Comments: /* */ and //
```
/* This comment is
 * several lines long.
 * since it uses the CSS comment syntax,
 * it will appear in the CSS output. */
body { color: black; }

// These comments are only one line long each.
// They won't appear in the CSS output,
// since they use the single-line comment syntax.
a { color: green; }
```

is compiled to:

```
/* This comment is
 * several lines long.
 * since it uses the CSS comment syntax,
 * it will appear in the CSS output. */
body {
  color: black; }

a {
  color: green; }

```


##Introducing Mixins

```
@mixin border-radius($radius) {
  -webkit-border-radius: $radius;
     -moz-border-radius: $radius;
      -ms-border-radius: $radius;
          border-radius: $radius;
}

.box { @include border-radius(10px); }
```

is compiled to:

```
.box {
  -webkit-border-radius: 10px;
  -moz-border-radius: 10px;
  -ms-border-radius: 10px;
  border-radius: 10px;
}
```

***

```
@mixin linx ($link, $visit, $hover, $active) {
  a {
    color: $link;
    &:visited {
      color: $visit;
    }
    &:hover {
      color: $hover;   
    }
    &:active {
      color: $active;
    }
  }
}
```

usage

```
@include linx(white, blue, green, red);
```
```
```
```
```
```
```
```
