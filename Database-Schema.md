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
* ```:tag``` limited to integers despite being a string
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
* will need to figure out server avatar as well

### ```channels```

| column name   | data type | details                |
|---------------|-----------|------------------------|
| :id           | :integer  | not null, primary key  |
| :server_id    | :integer  | indexed, foreign key   |
| :channel_name | :string   | not null, indexed      |
| :channel_type | :string   | not null               |
| :created_at   | :datetime | not null               |
| :updated_at   | :datetime | not null               |

* ```:server_id``` references ```servers```
  * no not null constraint so that channels can either be in a server or be a direct message
* ```:channel_name``` is unique with reference to ```:server_id```'s scope
* ```:channel_type``` can be either "direct_message" or "channel"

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

### ```messages```

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| :id           | :integer  | not null, primary key          |
| :sender_id    | :integer  | not null, indexed, foreign key |
| :replied_id   | :integer  | indexed, foreign key           |
| :channel_id   | :integer  | not null, indexed, foreign key |
| :message_type | :string   | not null                       |
| :body         | :text     | not null                       |
| :created_at   | :datetime | not null                       |
| :updated_at   | :datetime | not null                       |

* ```:sender_id``` references ```users```
* ```:replied_id``` references ```messages```
* ```:channel_id``` references ```channels``` (and can be either a channel or direct message)
* ```:body``` will have limit to be determined later
* ```:message_type``` will either be "direct_message" or "channel_message"