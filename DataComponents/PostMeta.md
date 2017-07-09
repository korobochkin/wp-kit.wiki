PostMeta созданы для того чтобы управлять дополнительными данными для постов. Их отличительная особенность в том, что для работы необходимо указать Post ID, чтобы объект понимал, для какого поста вы хотите получить или сохранить информацию.

Укажите имя вашего PostMeta и все! Параметр видимости по умолчанию `false`, что необходимо для большинства случаев. Но вы также можете сделать ваш PostMeta видимым задав `true`. 

```php
namespace Your\Product\PostMeta;

use Korobochkin\WPKit\PostMeta\AbstractPostMeta;

class YourPostMeta extends AbstractPostMeta {

  public function __constructor() {
    $this
      ->setName('your_product_prefix_your_post_meta')

      // Visiblity is false by default but you can set true.
      ->setVisiblity(false);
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

## Visibility

Это значение устанавливает будет ли виден этот PostMeta на странице редактирования поста в специальном метабоксе. Если этот параметр установлен в false, то к началу имени опции автоматически добавится символ `_`. Это встроенная возможность самого WordPress. По умолчанию этот параметр имеет значение `false`.
