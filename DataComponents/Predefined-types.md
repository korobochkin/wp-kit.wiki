Набор заранее готовых классов для разных типов данных позволяет проще создавать нужные объекты. Эти классы самостоятельно устанавливают объекты DataTransformers для вашего объекта. Для этого нужно вызывать родительский конструктор внутри вашего.

Мы рассмотрим пример с использование `Option`, но другие типы работают аналогичным образом.

## Bool

```php
namespace YourName\YourProduct\Options;

use Korobochkin\WPKit\Options\Special\BoolOption;

class YourOption extends BoolOption {

  public function __constructor() {
    parent::__constructor();
    $this
      ->setName('your_product_prefix_your_option')
  }
  
  // You can write your own logic
  // for build constraint.
}
```

В результате этого при вызове `get()` вы всегда будете получать `bool` тип переменных, если он возвращается из WordPress.

## DateTime

```php
namespace YourName\YourProduct\Options;

use Korobochkin\WPKit\Options\Special\DateTimeOption;

class YourOption extends DateTimeOption {

  public function __constructor() {
    parent::__constructor();
    $this
      ->setName('your_product_prefix_your_option')
  }
}
```

## Numeric

```php
namespace YourName\YourProduct\Options;

use Korobochkin\WPKit\Options\Special\NumericOption;

class YourOption extends NumericOption {

  public function __constructor() {
    parent::__constructor();
    $this
      ->setName('your_product_prefix_your_option')
  }
}
```

## ❗ Использование DataTransformers

Следует помнить, что DataTransformers применяются, только для преобразования значений полученных из WordPress. При получении локального значения DataTransformers не используются.

Если вы хотите сделать преобразование самостоятельно, то можете использовать следующий код.

```php
$dataTransformer = $myOption->getDataTransformer(); 

$dataTransformer->transform($value);
// or
$dataTransformer->reverseTransform($value);
```
