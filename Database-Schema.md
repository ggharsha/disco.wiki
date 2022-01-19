### ```:users```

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

### ```:friendships```

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| :id         | :integer  | not null, primary key          |
| :user_id    | :integer  | not null, indexed, foreign key |
| :friend_id  | :integer  | not null, indexed, foreign key |
| :created_at | :datetime | not null                       |
| :updated_at | :datetime | not null                       |

* ```:user_id``` and ```:friend_id``` reference ```:users```
* index and uniqueness constraint on ```[:user_id, :friend_id]```

### ```:servers```

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| :id          | :integer  | not null, primary key          |
| :owner_id    | :integer  | not null, foreign key, indexed |
| :server_name | :string   | not null, indexed              |
| :public      | :boolean  | not null                       |
| :created_at  | :datetime | not null                       |
| :updated_at  | :datetime | not null                       |

* ```:owner_id``` references ```:users```

### ```:channels```

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| :id           | :integer  | not null, primary key          |
| :server_id    | :integer  | not null, indexed, foreign key |
| :channel_name | :string   | not null, indexed              |
| :created_at   | :datetime | not null                       |
| :updated_at   | :datetime | not null                       |

* ```:server_id``` references ```:servers```
* ```:channel_name``` is unique with reference to ```:server_id```'s scope

STOPPED EDITING HERE

### ```messages```

| column:     | data_type: | details:                  |
|-------------|------------|---------------------------|
| :id         | :integer   | null: false, unique: true |
| :body       | :text      | null: false               |
| :author_id  | :integer   | null: false               |
| :server_id  | :integer   | null: false               |
| :channel_id | :integer   | null: false               |

* index on: ```:author_id```, ```:server_id```, ```:channel_id```
* foreign keys: ```:author_id```, ```:server_id```, ```:channel_id```

### ```direct_messages```

| column:   | data_type: | details:                  |
|-----------|------------|---------------------------|
| :id       | :integer   | null: false, unique: true |
| :body     | :text      | null: false               |
| :user1_id | :integer   | null: false               |
| :user2_id | :integer   | null: false               |

* index on: ```:user1_id```, ```:user2_id```
* index and unique on pair of ```:user1_id``` and ```:user2_id```
* foreign keys: ```user1_id```, ```user2_id```