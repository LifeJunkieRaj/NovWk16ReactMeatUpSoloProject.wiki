# [Meatup Schema](https://dbdiagram.io/d/6033d4b6fcdcb6230b20f5c3)

Schema for PoistresQL using Sequelize ORM

`Users`
-----------------------------------------------------------------------------------------------------------

| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| id           | serial    | not null, primary key |
| firstName    | string    | not null              |
| lastName     | string    | not null              |
| email        | string    | not null, unique      |
| passwordHash | string    | not null, binary      |
| profileImage | string    |                       |
| locationName | string    | not null              |
| phoneNumber  | decimal   | unique                |
| createdAt    | DATE      | not null, defaultValue|
| updatedAt    | DATE      | not null, defaultValue|

- Sequelize hasMany Members association
- Sequelize hasMany Attendees association
- Sequelize hasMany Comments association

`Groups`
----------------------------------------------------------------------------------------------------
| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| id              | SERIAL    | not null, primary key |
| location        | string    | not null |
| groupImage      | string    | not null |
| titalName       | string    | not null              |
| groupVisibility | string    | not null              |
| description     | string    | not null              |
| createdAt       | DATE      | not null, defaultValue|
| updatedAt       | DATE      | not null, defaultValue|

- Sequelize hasMany Members association
- Sequelize hasMany Events association

`Members`
-------------------------------------------------------------------------------------------------------------

| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| id           | serial    | not null, primary key |
| userId       | integer   | not null, foreign key |
| groupId      | integer   | not null, foreign key |
| organizer    | boolean   | not null, unique      |
| createdAt    | DATE      | not null, defaultValue|
| updatedAt    | DATE      | not null, defaultValue|

- Sequelize belongsToMany Users association
- Sequelize belongsToMany Groups association

`Events`
-------------------------------------------------------------------------------------------------------------

| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| id           | serial    | not null, primary key |
| groupId      | string    | not null, foreign key |
| eventDetails | string    | not null              |
| eventImage   | string    | not null              |
| location     | string    | not null              |
| price        | decimal   | not null              |
| dateAndTime  | date      | not null              |
| eventImage   | string    |                       |
| phoneNumber  | NUMERIC   | unique                |
| createdAt    | DATE      | not null, defaultValue|
| updatedAt    | DATE      | not null, defaultValue|

- Sequelize belongsToMany Categories association
- Sequelize belongsToOne Group association

`Attendees`
-------------------------------------------------------------------------------------------------------------

| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| id           | serial    | not null, primary key |
| userId       | integer   | not null, foreign key |
| eventId      | integer   | not null, foreign key |
| createdAt    | DATE      | not null, defaultValue|
| updatedAt    | DATE      | not null, defaultValue|

- Sequelize belongsToMany Events association
- Sequelize belongsToMany Users

`Comments`
-------------------------------------------------------------------------------------------------------------

| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| id           | serial    | not null, primary key |
| userId       | integer   | not null, foreign key |
| eventId      | integer   | not null, foreign key |
| content      | string    | not null,             |
| createdAt    | DATE      | not null, defaultValue|
| updatedAt    | DATE      | not null, defaultValue|

- Sequelize belongsToOne Users association
- Sequelize belongsToOne Events association 

`Meats`
-------------------------------------------------------------------------------------------------------------

| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| id           | serial    | not null, primary key |
| meatName     | string    | not null              |
| createdAt    | DATE      | not null, defaultValue|
| updatedAt    | DATE      | not null, defaultValue|

- Sequelize belongsToMany Categories association 

`Cuisine`
-------------------------------------------------------------------------------------------------------------

| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| id           | serial    | not null, primary key |
| cuisineType  | string    | not null              |
| createdAt    | DATE      | not null, defaultValue|
| updatedAt    | DATE      | not null, defaultValue|

- SequeliZe belongsToMany Categories association

`EventCuisines`
-------------------------------------------------------------------------------------------------------------

| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| id           | serial    | not null, primary key |
| cuisineId    | integer   | not null, foreign key |
| eventId      | integer   | not null, foreign key |
| createdAt    | DATE      | not null, defaultValue|
| updatedAt    | DATE      | not null, defaultValue|

- Sequelize hasMany Cuisines association
- Sequelize hasMany Events association

`EventMeats`
-------------------------------------------------------------------------------------------------------------

| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| id           | serial    | not null, primary key |
| meatId       | integer   | not null, foreign key |
| eventId      | integer   | not null, foreign key |
| createdAt    | DATE      | not null, defaultValue|
| updatedAt    | DATE      | not null, defaultValue|

- Sequelize hasMany Meats association
- Sequelize hasMany Events association
