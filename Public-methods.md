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
This method sets an array of smilies. / Метод задает массив смайлов.

**$smilies**<br>
Array of smilies. / Массив смайлов.

### Example
``` php
$parser = new Parserus();

$parser->setSmilies([
    ':)' => 'http://example.com/smilies/smile.png',
    ';)' => 'http://example.com/smilies/wink.png',
]);
```
***
``` php
Parserus setSmTpl ( string $tpl [, string $tag = 'img' [, array $bl = array('url') ]] )
```
This method sets a template for display of smilies. / Метод устанавливает шаблон для отображения смайлов.

**$tpl**<br>
Template / Шаблон. (`<img src="{url}" alt="{alt}">`)

**$tag**<br>
BB-code name. / Имя bb-кода.

**$bl**<br>
Array with names of bb-codes in which smiles won't be displayed under any condition. / Массив с именами bb-кодов, в которых смайлы не будут отображаться ни при каком условии.
### Example
``` php
$parser = new Parserus();

$parser->setSmilies([
    ':)' => 'http://example.com/smilies/smile.png',
    ';)' => 'http://example.com/smilies/wink.png',
])->setSmTpl('<img src="{url}" alt="{alt}">');
```
***
``` php
Parserus detectSmilies ( )
```
This method activates (if there is an opportunity) display of smilies on the current tree of tags. / Метод включает (если есть возможность) отображение смайлов на текущем дереве тегов.
### Example
``` php
$parser = new Parserus();

echo $parser->setSmilies([
    ':)' => 'http://example.com/smilies/smile.png',
    ';)' => 'http://example.com/smilies/wink.png',
])->addBBCode([
    'tag' => 'img',
    'type' => 'img',
    'parents' => ['inline', 'block', 'url'],
    'text only' => true,
    'attrs' => [
        'Def' => [
            'body format' => '%^(?:(?:ht|f)tps?://[^\x00-\x1f\s<"]+|data:image/[a-z]+;base64,(?:[a-zA-Z\d/\+\=]+))$%D'
        ],
        'no attr' => [
            'body format' => '%^(?:(?:ht|f)tps?://[^\x00-\x1f\s<"]+|data:image/[a-z]+;base64,(?:[a-zA-Z\d/\+\=]+))$%D'
        ],
    ],
    'handler' => function($body, $attrs, $parser) {
        if (! isset($attrs['Def'])) {
            $attrs['Def'] = (substr($body, 0, 11) === 'data:image/') ? 'base64' : basename($body);
        }
        return '<img src="' . $body . '" alt="' . $attrs['Def'] . '">';
    },
])->setSmTpl('<img src="{url}" alt="{alt}">')
  ->parse(":)\n;)")
  ->detectSmilies()
  ->getHTML();

#output: <img src="http://example.com/smilies/smile.png" alt=":)"><br><img src="http://example.com/smilies/wink.png" alt=";)">
```
***
``` php
Parserus setWhiteList ( mixed $list )
```

### Example
``` php
```
***
``` php
Parserus setBlackList ( mixed $list )
```

### Example
``` php
```
***
``` php
Parserus setAttr ( string $name, mixed $val )
```

### Example
``` php
```
***
``` php
mixed attr ( string $name )
```

### Example
``` php
```
***
``` php
Parserus parse ( string $text [, array $opts = array() ] )
```

### Example
``` php
```
***
``` php
string getHtml ( )
```

***
``` php
string getCode ( )
```

### Example
``` php
```
***
``` php
void detectUrls ( )
```

### Example
``` php
```
***
``` php
bool stripEmptyTags ( [ string $mask = '' [, bool $flag = false ]] )
```

### Example
``` php
```
***
``` php
array getErrors ( [ array $lang = array() ] )
```

### Example
``` php
```
***
``` php
string e ( string $text )
```

### Example
``` php
```
