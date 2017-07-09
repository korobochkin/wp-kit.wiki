Отличительная особенность `Transients` от `Options` в том, что они имеют время экспирации. Вы могли сталкиваться с временем экспирации при вызове функции `update_transient(mixed $value, int $expiration)`. Здесь помимо самого значения мы привыкли передавать время экспирации в качестве второго аргумента. Похожая механика может быть использована и при работе с объектами `Transients`.

```php
namespace Your\Product\Transients;

use Korobochkin\WPKit\Transients\AbstractTransient;

class YourTransient extends AbstractTransient {

  public function __constructor() {
    $this
      ->setName('your_product_prefix_your_transient')

      // Number of seconds after transient will expire
      // Constants like HOUR_IN_SECONDS defined by WordPress core in wp-includes/default-constants.php.
      ->setExpiration(HOUR_IN_SECONDS);
  }

  public function buildConstraint() {
    return null;
  }
}
```
