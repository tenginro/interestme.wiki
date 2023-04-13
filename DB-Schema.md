Welcome to the interestme wiki!

<img width="903" alt="Screenshot 2023-04-12 at 21 33 49" src="https://user-images.githubusercontent.com/108156588/231623254-9307c28f-f7ea-4b29-9c14-23fc14e9ac29.png">



`# interestme Database Schema

## Tables
- users
- boards
- pins
- board_pins
- follows


## `users`
| **Column Name** | **Data Type** | **Details** |
| --- | --- | --- |
| *id* | Integer | Primary Key, Not Null 
| *first_name* | String(50) | Not Null |
| *last_name* | String(50) | Not Null |
| *username* | String(50) | Not Null |
| *email* | String(255) | Not Null |
| *hashed_password* | String(50) | Not Null |
| *about* | String(255) | |

## `boards`
| **Column Name** | **Data Type** | **Details** |
| --- | --- | --- |
| *id* | Integer | Primary Key, Not Null |
| *user_id* | Integer | Foreign Key References `users.id` |
| *name* | String(75) | Not Null |
| *description* | String(255) | Not Null |
| *board_cover* | String(255) | Not Null |
| *secret* | Boolean | Default `False` |

## `pins`
| **Column Name** | **Data Type** | **Details** |
| --- | --- | --- |
| *id* | Integer | Primary Key, Not Null |
| *user_id* | Integer | Foreign Key References `users.id` |
| *board_id* | Integer | Foreign Key References `boards.id` |
| *name* | String(50) | Not Null |
| *description* | String(255) | Not Null |
| *category* | String(50) | |
| *url* | String(255) | |

## `follows`
| **Column Name** | **Data Type** | **Details** |
| --- | --- | --- |
| *id* | Integer | Primary Key, Not Null |
| *user_id* | Integer | Foreign Key References `users.id` |
| *following_id* | Integer | Foreign Key References 'users.id', Not Null |

`