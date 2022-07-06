<img width="965" alt="Screen Shot 2022-07-06 at 2 28 19 PM" src="https://user-images.githubusercontent.com/96637410/177646651-2cd71962-95df-4229-bbad-802271db20de.png">


## Users

| Column Name     | Data Type | Details          |
| --------------- | --------- | ---------------- |
| id              | integer   | primary key      |
| first_name      | string    | not null         |
| email           | string    | not null, unique |
| hashed_password | binary    | not null         |
| verified        | boolean   |                  |
| follower        | integer   |                  |

## Post

| Column Name | Data Type | Details     |
| ----------- | --------- | ----------- |
| id          | integer   | primary key |
| user_id     | integer   | not null    |
| creation    | date      |             |
| likes       | integer   |             |
| content     | text      |             |


## Comment

| Column Name | Data Type | Details     |
| ----------- | --------- | ----------- |
| id          | integer   | primary key |
| user_id     | integer   | foreign key |
| creation    | date      |             |
| content     | text      |             |


## Following

| Column Name | Data Type | Details                 |
| ----------- | --------- | ----------------------- |
| following   | integer   |                         |
| follower    | integer   |                         |

## CommentLike

| Column Name | Data Type | Details                 |
| ----------- | --------- | ----------------------- |
| user_id     | integer   |                         |
| comment_id  | integer   |                         |
// Creating references
// You can also define relaionship separately
// > many-to-one; < one-to-many; - one-to-one
Ref: User.id < Post.user_id  
Ref: User.id < Comment.user_id
Ref: Post.id < Comment.post_id
Ref: User.id < CommentLike.user_id
Ref: User.id - Following.follower
Ref: User.id - Following.following