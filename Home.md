Welcome to the WP Kit wiki!

You can find here materials (documentation) for fully understand how WP Kit works and how you can use it right now in your projects.

# Data Components
* Options
* Transients
* Post Meta

## Data Transformers

Objects which can transform your data in different types. For example you saving boolean `true` as '1' in the DB. The `BooleanToStringTransformer` transforms for you `true` into '1' and '1' to `true` then you retreiving value back from WordPress.

## Special Data Components

Each data component have three special predefined types. Actually all of them (from Options, Transients and Post Meta) are the same. And difference with plain Option class in only it have predefined **Data Transfomer**, default value, and Constraints.