Do let phpReport monitor group changes and trigger desired actions you need to tell which data should be compared.

To do so you can either name an attribute within an object, the name of an array element or return a value from an closure. 

For each group call the group method with this signature:

```php
group($name, $value, $headerAction = null, $footerAction = null) 
```php

**name** the name of the group. The name can be used to obtain the current value and will used to build method names for group header and group footer actions.

**value** the name of the attribute within an data object or the name of an array element when the data row is an array. It can also be an closure. Closures will be called with $row and $rowKey parameters.

**headerAction** Optional replacement of the default header action. 
**footerAction** Optional replacement of the default footer action. 