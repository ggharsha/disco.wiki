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

### ```channels```

| column:    | data_type: | details:                  |
|------------|------------|---------------------------|
| :id        | :integer   | null: false, unique: true |
| :name      | :string    | null: false               |
| :server_id | :integer   | null: false               |

* index on: ```:name```, ```:server_id```
* unique ```:name``` within scope of ```:server_id```

### ```messages```

### ```direct_messages```