WIP: This page is not finished yet!

Data Components are the components which work with data. WP Kit включает в себя набор классов для нескольких типов данных WordPress: Options (+ Settings), Transients and PostMeta. Все они схожи с друг другом, но имеют свои отличительные особенности обусловленные их дизайном и назначением.

* Что не так с Options, Transients and PostMeta в WordPress?
* The key difference between Options, Transients and PostMeta objects
* Компоненты
  * Options (+ Settings)
  * PostMeta
  * Transients
* Data Transformers
* [Validation and Constraints](Validation-and-Constraints)
* [Default values](Default-values)
* Predefined types of values

* Существующие типы данных
  * Abstract
  * String
  * Numeric (for integer and floats)
  * Bool
  * DateTime

## Что не так с Options, Transients and PostMeta в WordPress?

Options, Transients and PostMeta это потрясающие части WordPress, которые дают разработчикам множество возможностей и позволяют хранить большое количество данных не прибегая к созданию новых таблиц в базе данных. Но работа с этими данными достаточно слабо организована и стандартизированна в WordPress. Сталкиваясь с ними при разработке, нередко код становится сложным и непонятным. WP Kit предоставляет дополнительные потрясающие возможности для работы с этими данными, чтобы сделать вашу работу удобнее, а продукты более надежными и дружелюбными для пользователей.

### Основные минусы при работе с Options, Transients and PostMeta

**1. Проверка данных (sanitizing).** Осуществлять проверки любых данных в WordPress непростая задача. Все что предоставляет нам ядро WordPress это функция `is_email()`. WP Kit стандартизирует валидацию данных, генерацию и вывод ошибок. **40+ валидаторов для любых типов данных уже готовы к использованию.**  
👉  [Validation and Constraints](Validation-and-Constraints) 🤘 

**2. Значения по умолчанию.** Каждая настройка, как правило, должна иметь значение по умолчанию. Но что если вместо значения вы получаете `false` (что означает, что настройка не существует в базе данных)? Да, вы каждый раз должны указывать значение по умолчанию в десятках мест в своем коде. Это очень неудобно.  
👉 [Default values](Default-values) 🤘

**3. Типы данных.** После сохранения `boolean` и `integer` типы всегда преобразуются в `string`. Это необходимо для хранения данных, но при работе в коде ужасно неудобно.

**4. Удаление данных.** Как часто вы видели плагины, которые удаляют за собой все настройки? Я считаю, что это вызвано тем, что использование всех этих данных разбросано по всему коду и вспомнить все названия сложно и лень. Было бы здорово, если все имена хранились в одном месте и можно было вызвать `deleteAll()` во время удаления плагина?

**5. Имена нужно писать вручную. Нет autocomplete.** Каждый раз сохраняя или получая данные необходимо вручную написать имя данных. Из-за этого многие авторы делают названия своих данных без префиксов или просто дают странные названия в разной стилистике.

## The key difference between Options, Transients and PostMeta objects

Options и Settings предназначены для работы с опциями, доступ к которым обычно осуществляется с помощью функций `update_option()`, `get_option()` и `delete_option()`.

`Settings` работают в связи с `Options` и предназначены для связки `Options` с WordPress Settings API. По факту они дают возможность дополнительно задать option group, что делает работу с `Options` еще удобнее если вы позволяете изменять их на страницах настроек вашего плагина.

Transients в отличие от `Options` работают с транзиентами. Их отличительная особенность от `Options` в том, что они имеют время экспирации. Вы могли сталкиваться с временем экспирации при вызове функции `update_transient(mixed $value, int $expiration)`. Здесь помимо самого значения мы привыкли передавать время экспирации в качестве второго аргумента. Похожая механика может быть использована и при работе с объектами `Transients`.

`PostMeta` созданы для работы с дополнительной информацией постов. В отличие от `Options` и `Transients`, где для сохранения или получения значения достаточно указать название (имя), в `PostMeta` необходимо дополнительно задать ID поста, с которым вы работаете.

## Components. Options and Settings

Эти классы и сущности используются чаще всего. Наверняка если вы делали свой плагин, то создавали страницы настроек, где пользователи могут самостоятельно их изменять и сохранять.

## Data Transformers

Data Transformers это специальные объекты, идея которых подчерпнута из работы Symfony Forms. Их использование позволит сэкономить кучу времени и сделать код более надежным и читаемым.

Когда вы работаете с данными в WordPress, то наверняка замечали, что после сохранения integer, boolean or floats values always converted to strings.

Более того, разные **функции WordPress могут по разному сохранять значения или не сохранять их вовсе**. Эти особенности поведения можно отнести к багам WordPress. Мы рассмотрим примеры ниже.

Например, если вы сохраняли число (integer) с помощью функции `update_option()`, то после сохранения оно будет преобразовано в строчку.

```php
$counter = 1;
// $counter имеет тип integer
// Lets save our value which represents the integer.
update_option('awesome_counter', $counter);

// But if you retreive it back WordPress returns string
$counter = get_option('awesome_counter');
// $counter  имеет тип string
```

Еще более странная ситуация, если вы сохраняете boolean тип. После сохранения `true` или `false` преобразуются в `'1'` или `'0'` соответственно.

```php
$flag = true;
update_option('awesome_flag', $flag);

// Retrieve from WordPress
$flag = get_option('awesome_flag');
// $flag сейчас содержит строчку '1'
```

Объекты DataTransformers могут производить любые преобразования. Например, WP Kit уже содержит специальный класс, у которого установлен специальный трансформер, который превращает timestamp в `\DateTime` instance. Это сокращает код и делает его приятнее.

```php
use Korobochkin\WPKit\Options\Special\DateTimeOption;

$option = new DateTimeOption();

$dateTime = $option->get();
// $dateTime содержит объект \DateTime
```
Если вы хотите получить значение без использования Data Transformers, то можно воспользоваться методом `getValueFromWordPress()`.

```php
use Korobochkin\WPKit\Options\Special\DateTimeOption;
$option = new DateTimeOption();
$dateTime = $option->getValueFromWordPress();
// $dateTime содержит строчку с timestamp
```

Вы можете самостоятельно создавать DataTransformers для любых преобразований. Например, сохраненный в базе данных post ID может быть автоматически преобразован в `\WP_Post` instance и не прийдется каждый раз дополнительно писать вызов `get_post($option->get())`.
