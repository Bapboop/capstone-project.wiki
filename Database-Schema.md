![image](https://user-images.githubusercontent.com/6257940/154105564-9bdf7e41-4b14-4832-9252-7145f411a909.png)

## Users

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | primary key, not null |
| username     | string(50) | not null, unique      |
| email       | string(255) | not null, unique      | 
| profile_pic | string(255) | |          
| hashed_password   | string(60)      | not null |

- Associations:
  - User has many posts.
  - User has many comments.
  - User has many liked posts.
  - User has many followers
  - User follows many.

## Post

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | primary key, not null |
| photo_url   | string | not null   |
| description   | string(255) |     | 
| user_id  | integer |  foreign key, not null   | 

- Associations:
  - user_id references the owner of the post.
  
  - The post has many comments
  - The post has many likes

## Comments

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | primary key, not null |
| comment   | string(255) | not null   |
| user_id  | integer |  foreign key, not null   | 
| post_id  | integer |  foreign key, not null   | 

- Associations:
  - user_id references the owner of the comment
  - post_id references the post the comment belongs to


## Following

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | primary key, not null |
| follower_id    | integer | not null, unique      |
| followed_id     | integer | not null, unique      | 

- Associations:
  - follower_id references the user that is following.
  - followed_id references the user that is being followed.


## Likes

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | primary key, not null |
| user_id   | integer | not null, unique      |
| post_id    | integer | not null, unique      | 

- Associations:
  - user_id references the user who liked the post.
  - post_id references the post being liked.





