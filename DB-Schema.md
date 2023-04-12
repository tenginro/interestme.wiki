Welcome to the interestme wiki!


![dbDiagram](https://user-images.githubusercontent.com/108156588/230241330-4bc59aa0-a5e5-4dc4-b402-e3dd23bf3f01.png)

`# interestme Database Schema

## Tables
- users
- boards
- pins
- board_pins
- follows


## Relationships
- ONE User has MANY Boards
- One User has MANY Pins
- ONE User has MANY Follows
- MANY Boards have MANY Pins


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