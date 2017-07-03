# Data Components

Data Components are the components which work with data. For example: Options (+ Settings), Transients and Post Meta. Все они схожи с друг другом, но имеют свои отличительные особенности обусловленные их дизайном и назначением.

 * The difference between Options, Transients and Post Meta
 * Data Transformers
 * Validation and Constraints
 * Default values
 * Predefined types of values

## The difference between Options, Transients and Post Meta

Options и Settings предназначены для работы с опциями, доступ к которым обычно осуществляется с помощью функция `update_option()`, `get_option()` и `delete_option()`.

Transients в отличие от Options работают с транзиентами. Их отличительная особенность от Options в том, что они имеют время экспирации. Вы могли сталкиваться с временем экспирации при использовании функции `update_transient(mixed $value, int $expiration)`.

Post Meta созданы для работы с дополнительной информацией для постов. В отличие от Options и Transients где для сохранения или получения значения достаточно указать название (имя), в Post Meta необходимо дополнительно задать ID поста, с которым вы работаете.
