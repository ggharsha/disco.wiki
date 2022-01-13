### ```users```

| column:          | data_type: | details:                  |
|------------------|------------|---------------------------|
| :id              | :integer   | null: false, unique: true |
| :email           | :string    | null: false, unique: true |
| :username        | :string    | null: false, unique: true |
| :password_digest | :string    | null: false               |
| :session_token   | :string    | null: false, unique: true |

* index on: ```:email```, ```:username```, ```:session_token```

### ```servers```

| column:   | data_type: | details:                  |
|-----------|------------|---------------------------|
| :id       | :integer   | null: false, unique: true |
| :name     | :string    | null: false               |
| :owner_id | :integer   | null: false               |

* index on: ```:name```, ```:owner_id```
* foreign keys: ```:owner_id```

### ```channels```

| column:    | data_type: | details:                  |
|------------|------------|---------------------------|
| :id        | :integer   | null: false, unique: true |
| :name      | :string    | null: false               |
| :server_id | :integer   | null: false               |

* index on: ```:name```, ```:server_id```
* unique ```:name``` within scope of ```:server_id```
* foreign keys: ```:server_id```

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