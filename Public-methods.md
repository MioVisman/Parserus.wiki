``` php
Parserus addBBCode ( array $bb )
```
This method adds one bb-code to the parcer. / Метод добавляет в парсер один bb-код.

**$bb**<br>
The array describing a bb-code. / Массив с описанием bb-кода.

### Example

``` php
$parser = new Parserus();

$parser->addBBCode([
    'tag' => 'code',
    'type' => 'block',
    'recursive' => true,
    'text only' => true,
    'pre' => true,
    'attrs' => [
        'Def' => true,
        'no attr' => true,
    ],
    'handler' => function($body, $attrs) {
        $body = trim($body, "\n");
        $class = substr_count($body, "\n") > 28 ? ' class="vscroll"' : '';
        return '<div class="codebox"><pre' . $class . '><code>' . $body . '</code></pre></div>';
    },
]);
```
***
``` php
Parserus setBBCodes ( array $bbcodes )
```
This method sets an array of bb-codes. / Метод задает массив bb-кодов.

**$bbcodes**<br>
Array of descriptions of bb-codes. / Массив описаний bb-кодов.

### Example

``` php
$parser = new Parserus();

$parser->setBBCodes([
    ['tag' => 'b',
     'handler' => function($body) {
         return '<b>' . $body . '</b>';
     },
    ],
    ['tag' => 'i',
     'handler' => function($body) {
         return '<i>' . $body . '</i>';
     },
    ],
]);
```
***
``` php
Parserus setSmilies ( array $smilies )
```

### Example

***
``` php
Parserus setSmTpl ( string $tpl [, string $tag = 'img' [, array $bl = array('url') ]] )
```

### Example

***
``` php
Parserus detectSmilies ( )
```

### Example

***
``` php
Parserus setWhiteList ( mixed $list )
```

### Example

***
``` php
Parserus setBlackList ( mixed $list )
```

### Example

***
``` php
Parserus setAttr ( string $name, mixed $val )
```

### Example

***
``` php
mixed attr ( string $name )
```

### Example

***
``` php
Parserus parse ( string $text [, array $opts = array() ] )
```

### Example

***
``` php
string getHtml ( )
```

***
``` php
string getCode ( )
```

### Example

***
``` php
void detectUrls ( )
```

### Example

***
``` php
bool stripEmptyTags ( [ string $mask = '' [, bool $flag = false ]] )
```

### Example

***
``` php
array getErrors ( [ array $lang = array() ] )
```

### Example

***
``` php
string e ( string $text )
```

### Example
