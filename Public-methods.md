## addBBCode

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

## setBBCodes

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

## setSmilies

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

## setSmTpl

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

## detectSmilies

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

## setWhiteList

``` php
Parserus setWhiteList ( mixed $list )
```
This method sets the list of the allowed bb-codes. / Метод устанавливает список разрешенных bb-кодов.

**$list**<br>
Array of names of bb-codes or null. / Массив наименований bb-кодов или null.<br>
The value type different from an array switches off filtering. / Тип значения отличающийся от массива выключает фильтрацию.  
### Example
``` php
$parser = new Parserus();

$parser->setWhiteList(['b','i','u','s','color']);
```
***

## setBlackList

``` php
Parserus setBlackList ( mixed $list )
```
This method sets the list of the forbidden bb-codes. / Метод устанавливает список запрещенных bb-кодов

**$list**<br>
Array of names of bb-codes or null. / Массив наименований bb-кодов или null.<br>
Only not the empty array switches on filtering. / Только не пустой массив включает фильтрацию.  
### Example
``` php
$parser = new Parserus();

$parser->setBlackList(['url','img','email','list','*']);
```
***

## setAttr

``` php
Parserus setAttr ( string $name, mixed $val )
```
This method sets variable value for possible use in bb-codes. / Метод задает значение переменной для возможного использования в bb-кодах.

**$name**<br>
Variable name. / Имя переменной.

**$val**<br>
Variable value. / Значение переменной.
### Example
``` php
$parser = new Parserus();

$parser->setAttr('baseUrl', 'http://exemle.com/');
```
***

## attr

``` php
mixed attr ( string $name )
```

### Example
``` php
```
***

## parse

``` php
Parserus parse ( string $text [, array $opts = array() ] )
```

### Example
``` php
```
***

## getHtml

``` php
string getHtml ( )
```

### Example
``` php
```
***

## getCode

``` php
string getCode ( )
```

### Example
``` php
```
***

## detectUrls

``` php
void detectUrls ( )
```

### Example
``` php
```
***

## stripEmptyTags

``` php
bool stripEmptyTags ( [ string $mask = '' [, bool $flag = false ]] )
```

### Example
``` php
```
***

## getErrors

``` php
array getErrors ( [ array $lang = array() ] )
```

### Example
``` php
```
***

## e

``` php
string e ( string $text )
```
This method will transform special characters to HTML entities. / Метод преобразует специальные символы в HTML-сущности.
### Example
``` php
$parser = new Parserus();

echo $parser->e("<'abcde'>");

#output: &lt;&apos;abcde&apos;&gt;
```
