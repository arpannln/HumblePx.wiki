**users**

| Column Name     |  Data Type    | Details      |
| -------------   | ------------- | ------------ |
| id            | integer  | not null
| username      | string  | not null, unique
| img_url       | string  | not null
| password_digest | string  | not null
| session_token  | string  | not null unique
| cover_url  | string  | not null

Associations: 
    
    has_many :photos,
    primary_key: :id, 
    foreign_key: :author_id,
    class_name: 'Photos'

    has_many :follows,
    primary_key: :id, 
    foreign_key: :followee_id,
    class_name: 'Follow'

    has_many :following,
    primary_key: :id, 
    foreign_key: :follower_id,
    class_name: 'Follow'

    has_many :followees,
    through: :following,
    source: :followee

    has_many :followers,
    through: :follow,
    source: :follower

**photos**

| Column Name     |  Data Type    | Details      |
| -------------   | ------------- | ------------ |
| id            | integer  | not null
| title     | string  | not null, unique
| img_url       | string  | not null
| author_id | integer | not null, indexed

    has_one :author,
    primary_key: :id, 
    foreign_key: :author_id,
    class_name: 'User'

    

**follows** (join table)

| Column Name     |  Data Type    | Details      |
| -------------   | ------------- | ------------ |
| id            | integer  | not null
| follower_id            | integer  | not null, indexed
| followee_id    | integer  | not null, indexed

    belongs_to :follower,
    primary_key: :id, 
    foreign_key: :follower_id,
    class_name: 'User' 
    
    belongs_to :followee,
    primary_key: :id, 
    foreign_key: :followee_id,
    class_name: 'User' 
