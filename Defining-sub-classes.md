In the example in the previous section, `Power` appears in an `@"export ..."` declaration within 
the class. This results in the enum being exported within the namespace of the class. A constant
under the same name is added to the class itself providing the full class path:

```php
<?php

echo Avenger::Power, "\n";

?>
```
```
marvel\Avenger\Power
```

Since strings can be used to reference classes in PHP, you can access the enum either through the 
class or import it separately:

```php
<?php

use marvel\Avenger\Power;

echo Avenger::Power::mutant, "\n";
echo Power::mutant, "\n";

?>
```
```
1
1
```

Sub-classes can be exported in the same manner.
