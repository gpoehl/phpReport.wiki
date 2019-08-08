phpReport is able to handle multi dimensional data input.

This might be required for multi-dimensional arrays, for one to many relations for objects or for relationships in a database when you dont want initially join tables.

phpReport allows even getting data from different sources in an single instance.

To work with multiple dimensions you have to call the data method.

```php
data($source, $noData = null, $rowDetail = null, $noGroupChange = null, array $parameters = null)   
```php