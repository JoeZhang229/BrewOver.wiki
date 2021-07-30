# Database Schema

![Visual Database Diagram](https://github.com/JoeZhang229/BrewOver/blob/main/BrewOver.png)

### `users`
|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| username       | string    | not null, unique          |
| avatar         | string    |                           |
| email          | string    | not null, unique          |
| hashedPassword | string    | not null                  |
| firstName      | string    | not null                  |
| lastName       | string    | not null                  |
| created-at     | timestamp | not null                  |
| updated-at     | timestamp | not null                  |

### `Cocktails`
|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| name           | varchar   | not null                  |
| ingredients    | varchar   | not null                  |
| ABV            | integer   | not null                  |
| instructions   | varchar   | not null                  |
| description    | varchar   | not null                  |
| glassType      | varchar   | not null                  |
| image          | varchar   | not null                  |
| created_at     | timestamp | not null                  |
| updated-at     | timestamp | not null                  |

### `Beers`
|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| name           | varchar   | not null                  |
| malt           | varchar   | not null                  |
| hops           | varchar   | not null                  |
| yeast          | varchar   | not null                  |
| ABV            | integer   | not null                  |
| description    | varchar   | not null                  |
| first_brewed   | varchar   | not null                  |
| image          | varchar   | not null                  |
| created_at     | timestamp | not null                  |
| updated-at     | timestamp | not null                  |

### `Reviews`
|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| userId         | integer   | not null, foreign key     |
| drinkId        | integer   | not null, foreign key     |
| rating         | integer   |                           |
| comment        |varchar(1000)|                          |

### `Drinks_Collection`
|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| userId         | integer   | not null, foreign key     |
| beerId         | integer   | not null, foreign key     |
| cocktailId     | integer   | not null, foreign key     |

