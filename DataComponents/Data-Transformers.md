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
