Each bb-code is declared by means of an array. / Каждый bb-код объявляется с помощью массива.

## Structure
* 'tag' => `string`, `required`<br>BB-code name. / Имя bb-кода.<br><br>
* 'type' => `string`<br>BB-code type. / Тип bb-кода.<br>`inline` by default. / По умолчанию `inline`.<br><br>
* 'parents' => `array`<br>Types of a parent bb-code. / Типы родительского bb-кода.<br>`['inline', 'block']` by default for `inline` bb-codes, `['block']` by default for other bb-codes. / По умолчанию `['inline', 'block']` для bb-кода с типом `inline` и `['block']` для других типов.<br><br>
* 'handler' => `null`|`Closure`<br>The processor for HTML output. / Обработчик для вывода HTML.<br>`null` by default. / По умолчанию `null`.<br><br>
* 'recursive' => `true`<br>It is the recursive bb-code. Before the end of recursion doesn't react to other bb-codes. / Это рекурсивный bb-код. До окончания рекурсии не реагирует на другие bb-коды.<br>`null` by default. / По умолчанию `null`.<br><br>
* 'text only' => `true`<br>This bb-code contains only the text. / Этот bb-код содержит только текст.<br>`null` by default. / По умолчанию `null`.<br><br>
* 'pre' => `true`<br>Characters the new line, tabulation and spaces standing nearby won't be replaced. / Символы перевод строки, табуляция и пробелы стоящие рядом не будут заменены.<br>`null` by default. / По умолчанию `null`.<br><br>
* 'single' => `true`<br>Single tag. / Одиночный тег.<br>`null` by default. / По умолчанию `null`.<br><br>
* 'self nesting' => `bool`<br>May it be nested a bb-code in same. / Может ли это bb-код быть вложен в такой же.<br>`false` by default. / По умолчанию `false`.<br><br>

...