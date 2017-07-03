# Data Components

WIP: This page is not finished yet!

Data Components are the components which work with data. For example: Options (+ Settings), Transients and Post Meta. Все они схожи с друг другом, но имеют свои отличительные особенности обусловленные их дизайном и назначением.

 * The key difference between Options, Transients and PostMeta objects
 * Общая схема работы.
 * Компоненты
  * Options (+ Settings)
  * Transients
  * PostMeta
 * Data Transformers
 * Validation and Constraints
 * Default values
 * Predefined types of values

 * Существующие типы данных
  * Abstract
  * String
  * Numeric (for integer and floats)
  * Bool
  * DateTime

## The key difference between Options, Transients and PostMeta objects

Options и Settings предназначены для работы с опциями, доступ к которым обычно осуществляется с помощью функций `update_option()`, `get_option()` и `delete_option()`.

`Settings` работают в связи с `Options` и предназначены для связки `Options` с WordPress Settings API. По факту они дают возможность дополнительно задать option group, что делает работу с `Options` еще удобнее если вы позволяете изменять их на страницах настроек вашего плагина или темы.

Transients в отличие от `Options` работают с транзиентами. Их отличительная особенность от `Options` в том, что они имеют время экспирации. Вы могли сталкиваться с временем экспирации при вызове функции `update_transient(mixed $value, int $expiration)`. Здесь помимо самого значения мы привыкли передавать время экспирации в качестве второго аргумента. Похожая механика может быть использована и при работе с объектами `Transients`.

`PostMeta` созданы для работы с дополнительной информацией постов. В отличие от `Options` и `Transients`, где для сохранения или получения значения достаточно указать название (имя), в `PostMeta` необходимо дополнительно задать ID поста, с которым вы работаете.

## Components. Options and Settings

Эти классы и сущности используются чаще всего. Наверняка если вы делали свой плагин, то создавали страницы настроек, где пользователи могут самостоятельно их изменять и сохранять.

## Data Transformers

Data Transformers это специальные объекты, идея которых подчерпнута из работы Symfony Forms. Их использование позволит сэкономить кучу времени и сделать код более надежным и читаемым.

Когда вы работаете с данными в WordPress, то наверняка замечали, что после сохранения integer, boolean or floats values always converted to strings.

Более того, разные функции WordPress могут по разному сохранять значения или не сохранять их вовсе. Эти особенности поведения можно отнести к багам WordPress. Эти ситуации мы рассмотрим ниже.

 Например, если вы сохраняли число (integer) с помощью функции `update_option()`, то после сохранения оно будет преобразовано в строчку.

```php
$counter = 1;
// Lets save our value which represents the integer.
update_option('awesome_counter', $counter);

// But if you retreive it back WordPress returns string
$counterFromWP = get_option('awesome_counter');
// $counterFromWP has string type right now.
```

Еще более странная ситуация, если вы сохраняете bool переменные. С этим связано большое количество багов в существующих плагинах и темах. Все потому что после сохранения true или false они преобразуются в 1 или 0 соответственно. Что не всегда может дать предсказуемый результат.

```php
$flag = true;
update_option('awesome_flag', $flag);

// Retrieve from WordPress and get
```
