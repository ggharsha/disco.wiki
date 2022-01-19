### ```users```

| column name      | data type | details                    |
|------------------|-----------|----------------------------|
| :id              | :string   | not null, primary key      |
| :username        | :string   | not null                   |
| :tag             | :string   | not null, min: 4           |
| :email           | :string   | not null, indexed, unique  |
| :password_digest | :string   | not null                   |
| :session_token   | :string   | :not null, indexed, unique |
| :created_at      | :datetime | not null                   |
| :updated_at      | :datetime | not null                   |

* index and uniqueness constraint on ```[:username, :tag]```
* ```password``` has a minimum length of 8 characters
* will figure out avatar after

### ```friendships```

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| :id         | :integer  | not null, primary key          |
| :user_id    | :integer  | not null, indexed, foreign key |
| :friend_id  | :integer  | not null, indexed, foreign key |
| :created_at | :datetime | not null                       |
| :updated_at | :datetime | not null                       |

* ```:user_id``` and ```:friend_id``` reference ```users```
* index and uniqueness constraint on ```[:user_id, :friend_id]```

### ```servers```

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| :id          | :integer  | not null, primary key          |
| :owner_id    | :integer  | not null, foreign key, indexed |
| :server_name | :string   | not null, indexed              |
| :public      | :boolean  | not null                       |
| :created_at  | :datetime | not null                       |
| :updated_at  | :datetime | not null                       |

* ```:owner_id``` references ```users```

### ```channels```

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| :id           | :integer  | not null, primary key          |
| :server_id    | :integer  | not null, indexed, foreign key |
| :channel_name | :string   | not null, indexed              |
| :created_at   | :datetime | not null                       |
| :updated_at   | :datetime | not null                       |

* ```:server_id``` references ```servers```
* ```:channel_name``` is unique with reference to ```:server_id```'s scope

### ```memberships```

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| :id         | :integer  | not null, primary key          |
| :user_id    | :integer  | not null, indexed, foreign key |
| :server_id  | :integer  | not null, indexed, foreign key |
| :created_at | :datetime | not null                       |
| :updated_at | :datetime | not null                       |

* ```:user_id``` references ```users```
* ```:server_id``` references ```servers```

STOPPED EDITING HERE