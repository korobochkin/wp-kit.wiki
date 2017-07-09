Options and Settings классы созданы для работы с опциями и настройками и, в большинстве случаев используются в плагинах.

## Options

Как и в других DataComponents вы можете создавать отдельные классы, описывающие отдельные опции. Все необходимые параметры можно описывать в методе `__constructor()`. Необходимо лишь установить имя в конструкторе и implement `buildConstraint()`. Также вы можете указать autoload. По умолчанию установлено `true`, что подходит для большинства случаев.

```php
namespace Your\Product\Options;

use Korobochkin\WPKit\Options\AbstractOption;

class YourOption extends AbstractOption {

  public function __constructor() {
    $this
      ->setName('your_product_prefix_your_option')

      // Autoload is true by default but you can set false.
      ->setAutoload(true);
  }

  public function buildConstraint() {
    return array(
      new Constraints\NotNull(),
      new Constraints\Length(array(
        'min' => 2,
        'max' => 10,
        'minMessage' => 'Your custom message for min error.',
        'maxMessage' => 'Your custom message for max error.',
      )),
    );
  }
}
```

## Сохранение значение

Кроме стандартного метода `flush()` вы можете использовать метод `updateValue()`, который позволяет указывать два аргумента.

```php
$myOption->updateValue('new value', boolean $autoload);
```
Несмотря на это лучше задавать параметр автозагрузки внутри `__constructor()`.

## Settings

Классы Settings предназначены для связывания Options и WordPress Settings API. В настоящее время они находятся в разработке.  