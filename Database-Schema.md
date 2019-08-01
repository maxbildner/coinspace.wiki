[![Schema Diagram](https://raw.githubusercontent.com/wiki/maxbildner/coinbase/schema.png)](https://raw.githubusercontent.com/wiki/maxbildner/coinbase/schema.png)

##  ``Users``

| column name     | data type | details                      |
|-----------------|-----------|------------------------------|
| id              | integer   | null: false, primary key     |
| first_name      | string    | null: false                  |
| last_name       | string    | null: false                  |
| state           | string    | null: false                  |
| email           | string    | null: false, indexed, unique |
| password_digest | string    | null: false, indexed         |
| session_token   | string    | null: false, indexed         |
| created_at      | datetime  | null: false                  |
| updated_at      | datetime  | null: false                  |