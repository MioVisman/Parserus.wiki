Each bb-code is declared by means of an array. / Каждый bb-код объявляется с помощью массива.

It is a lot of examples: / Много примеров: [bbcodes_test.php](https://github.com/MioVisman/Parserus/blob/master/examples/bbcodes_test.php)

## Structure
* 'tag' => `string`, `required`<br>BB-code name. / Имя bb-кода.<br>Name format: `^[a-z\*][a-z\d-]{0,10}$`<br><br>
* 'type' => `string`<br>BB-code type. / Тип bb-кода.<br>`inline` by default. / По умолчанию `inline`.<br><br>
* 'parents' => `array`<br>Types of a parent bb-code. / Типы родительского bb-кода.<br>`['inline', 'block']` by default for `inline` bb-codes, `['block']` by default for other bb-codes. / По умолчанию `['inline', 'block']` для bb-кода с типом `inline` и `['block']` для других типов.<br><br>
* 'handler' => `null`|`Closure`<br>The processor for HTML output. / Обработчик для вывода HTML.<br>`null` by default. / По умолчанию `null`.<br><br>
* 'text handler' => `null`|`Closure` (**v 0.9.3+**)<br>The processor for TEXT output. / Обработчик для вывода текста без bb-кодов.<br>`null` by default. / По умолчанию `null`.<br><br>
* 'recursive' => `true`<br>It is the recursive bb-code. Before the end of recursion doesn't react to other bb-codes. / Это рекурсивный bb-код. До окончания рекурсии не реагирует на другие bb-коды.<br>`null` by default. / По умолчанию `null`.<br><br>
* 'text only' => `true`<br>This bb-code contains only the text. / Этот bb-код содержит только текст.<br>`null` by default. / По умолчанию `null`.<br><br>
* 'tags only' => `true`<br>This bb-code contains only other bb-codes. / Этот bb-код содержит только другие bb-коды.<br>`null` by default. / По умолчанию `null`.<br><br>
* 'pre' => `true`<br>Characters the new line, tabulation and spaces standing nearby won't be replaced. / Символы перевод строки, табуляция и пробелы стоящие рядом не будут заменены.<br>`null` by default. / По умолчанию `null`.<br><br>
* 'single' => `true`<br>Single tag. / Одиночный тег.<br>`null` by default. / По умолчанию `null`.<br><br>
* 'self nesting' => `bool` (**v 0.9.2+** `false` or `positive int`)<br>May it be nested a bb-code in same. **And how many times.** / Может ли это bb-код быть вложен в такой же. **И сколько раз.**<br>`false` by default. / По умолчанию `false`.<br><br>
* 'auto' => `bool`<br>Autoclosing of this tag with other bb-code. / Автозакрытие тега другим bb-кодом.<br>`true` by default for `inline` bb-codes, `false` by default for other bb-codes. / По умолчанию `true` для bb-кода с типом `inline` и `false` для других типов.<br><br>
* 'attrs' => `null`|`array`<br>Listing of attributes. / Перечисление атрибутов.<br>`null` by default. / По умолчанию `null`.<br><br>
  * 'no attr' => `true`|`array`<br>The description for this bb-code without attributes. / Описание для bb-кода без атрибутов.<br>The array contains rules for this bb-code body. / Массив содержит правила для  тела bb-кода.<br><br>
    * 'body format' => `string`<br>The regular expression, sets the rule for a tag body. / Регулярное выражение, задает правило для тела тега.<br>`null` by default. / По умолчанию `null`.<br>You shall remember about [the modifier](http://php.net/manual/en/reference.pcre.pattern.modifiers.php) `D`. / Помните про [модификатор](http://php.net/manual/ru/reference.pcre.pattern.modifiers.php) `D`.<br><br>
    * 'text only' => `true`<br>This bb-code contains only the text. / Этот bb-код содержит только текст.<br>`null` by default. / По умолчанию `null`.<br><br>
  * 'Def' => `true`|`array`<br>The description for primary attribute. / Описание для первичного атрибута.<br>The array contains rules for attribute and (or) the body of this bb-code. / Массив содержит правила для атрибута и(или) тела bb-кода.<br><br>
    * 'required' => `true`<br>Required attribute. / Обязательный атрибут.<br>`null` by default. / По умолчанию `null`.<br><br>
    * 'format' => `string`<br>The regular expression, sets the rule for attribute. / Регулярное выражение, задает правило для атрибута.<br>`null` by default. / По умолчанию `null`.<br><br>
    * 'body format' => `string`<br>The regular expression, sets the rule for a tag body. / Регулярное выражение, задает правило для тела тега.<br>`null` by default. / По умолчанию `null`.<br>You shall remember about [the modifier](http://php.net/manual/en/reference.pcre.pattern.modifiers.php) `D`. / Помните про [модификатор](http://php.net/manual/ru/reference.pcre.pattern.modifiers.php) `D`.<br><br>
    * 'text only' => `true`<br>This bb-code contains only the text. / Этот bb-код содержит только текст.<br>`null` by default. / По умолчанию `null`.<br><br>
  * 'name' => `true`|`array`<br>The description for secondary attribute with the `name` name. / Описание для вторичного атрибута с именем `name`.<br>The array contains rules for attribute and (or) the body of this bb-code. / Массив содержит правила для атрибута и(или) тела bb-кода.<br><br>
  * ...