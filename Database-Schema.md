<img width="965" alt="Screen Shot 2022-07-06 at 2 28 19 PM" src="https://user-images.githubusercontent.com/96637410/177646651-2cd71962-95df-4229-bbad-802271db20de.png">


// Creating tables
Table User {
  id int [pk, increment] // auto-increment
  full_name varchar
  emial varchar
  hashed_password varchar
  verified boolean
  follower int
}

Table Post {
  id int [pk]
  user_id integer
  creation date
  likes integer
  content text
 }

Table Comment {
  id int [pk]
  user_id int
  post_id int
  creation data
  comment text
}

Table CommentLike {
  user_id int
  comment_id int
  
}

Table Following {
  
  following int
  follower int
  
  
  
}
// Creating references
// You can also define relaionship separately
// > many-to-one; < one-to-many; - one-to-one
Ref: User.id < Post.user_id  
Ref: User.id < Comment.user_id
Ref: Post.id < Comment.post_id
Ref: User.id < CommentLike.user_id
Ref: User.id - Following.follower
Ref: User.id - Following.following