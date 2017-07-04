# Data Components

WIP: This page is not finished yet!

Data Components are the components which work with data. For example: Options (+ Settings), Transients and PostMeta. Все они схожи с друг другом, но имеют свои отличительные особенности обусловленные их дизайном и назначением.

* The key difference between Options, Transients and PostMeta objects  
* Компоненты
  * Options (+ Settings)
  * PostMeta
  * Transients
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

## Validation and Constraints

Валидация данных очень важна, потому что правильная проверка данных поможет избежать множества ошибок, сбоев и уязвимостей в работе вашего продукта. Ядро WordPress не предоставляет каких-либо инструментов для проверки. Все что, пожалуй, есть для разработчиков это функция `is_email()`.

Кроме того, в результате проверок очень часто нужно вывести ошибки выявленные при проверке или записать их в log файл.

Эта серия проблем действительно заставляет чувствовать дискомфорт, когда вы пишите код. И как правило в результате получается ужасный результат на десятки и сотни строчек кода, который плохо читается и работает не достаточно надежно. Потому что каждый раз писать сотни дотошных проверок бывает утомительно и скучно. Например, вот код из WooCommerce. Можете ли вы это прочитать и убедиться что все работает правильно? Эта проверка даже не влезает на экран моего ноутбука. И кроме того надо помнить что делают и возвращают функции вроде `wc_sanitize_taxonomy_name()`, вызываемые прямо внутри `if`.

```php
$taxonomy_exists    = taxonomy_exists( wc_attribute_taxonomy_name( $attribute['attribute_name'] ) );
$old_attribute_name = $wpdb->get_var( "SELECT attribute_name FROM {$wpdb->prefix}woocommerce_attribute_taxonomies WHERE attribute_id = $attribute_id" );
if ( $old_attribute_name != $attribute['attribute_name'] && wc_sanitize_taxonomy_name( $old_attribute_name ) != $attribute['attribute_name'] && $taxonomy_exists ) {
		return new WP_Error( 'error', sprintf( __( 'Slug "%s" is already in use. Change it, please.', 'woocommerce' ), sanitize_title( $attribute['attribute_name'] ) ) );
}
```

Для проверки данных WP Kit использует Symfony Validator component, который делает возможным любые типы проверок без головной боли. У этого подхода есть несколько преимуществ:

1. Любые типы проверок уже доступны и написаны заранее. Сссылка на список доступных проверок.
2. Тексты ошибок созданы заранее. Но вы также дополнительно можете задать свои собственные.
3. Логика проверки и ошибки создаются в виде отдельных классов и их можно использовать где угодно.
4. Можно создавать свои собственные правила для проверки.

## Default values

Без WP Kit это еще одна насущная проблема WordPress. Каждый раз, когда вы запрашиваете значение вы хотите получить его. Но что если оно не было сохранено и в ответ вернется `false`? Сегодня у разработчиков есть два пути.

Можно оздавать все настройки заранее в базе данных во время установки плагина. Но это неудобно тем, что при добавлении новых настроек и обновлении плагина вам нужно постоянно проверять и досохранять данные.

Второй метод сводится к тому, что разработчик каждый раз запрашивая значение проверяет, действительно ли оно есть. Если значение не существует, то используется какое-то значение по умолчанию записанное прямо в коде. Это крайне плохо потому что настройки вызываются во множестве мест и все эти проверки необходимо повторять каждый раз — есть шанс ошибиться и сделать свой код еще сложнее.

WP Kit предоставляет хорошее решение этой проблемы.
