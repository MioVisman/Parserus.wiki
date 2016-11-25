## __construct

``` php
$parser = new Parserus( [ int $flag = ENT_HTML5 ] );
```

**$flag**<br> 
A bit mask. Admissible values: **ENT_HTML401** | **ENT_XML1** | **ENT_XHTML** | **ENT_HTML5**. Is responsible for a method of conversion of some characters, for example: ", ', \n, \t.

Битовая маска. Допустимые значения: **ENT_HTML401** | **ENT_XML1** | **ENT_XHTML** | **ENT_HTML5**. Отвечает за способ преобразования некоторых символов, например: ", ', \n, \t.