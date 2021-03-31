
`Users`
| <!-- -->    | <!-- -->    |
|-------------|-------------|
| id        | PK         |
| username         | char, nullable         |
| email       | varchar, required        |
| hashedPassword         | varchar, nullable       |
| friend_ids         | int         |

`Items`
| <!-- -->    | <!-- -->    |
|-------------|-------------|
| id        | PK         |
| user_id        | int, ref: < Users.id        |
| Title     | varchar, required       |
| desc         | text      |
| img         | varchar        |

`Borrows`
| <!-- -->    | <!-- -->    |
|-------------|-------------|
| id        | PK         |
| friend_id        | int, ref: < Users.id        |
| item_id     | int, ref: < Items.id      |
| lent         | date, required    |
| returned         | date, nullable       |

***


![](https://i.imgur.com/YEUaQmI.png)