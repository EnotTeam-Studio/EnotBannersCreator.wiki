# Database configuration

## How to configurate?
To configure the database connection use `config.yml` in plugin folder:
```yaml
# Configuring the database connection
database:

  # The type of database. Supported: [sqlite, mysql, postgresql]
  type: sqlite

  # Configuring MySQL connection
  mysql:
    host: localhost
    port: 3306
    name: enotbannerscreator
    user: admin
    password: enotbannerscreator
    params:
      - 'autoReconnect=true'
      - 'useSSL=DISABLED'

  # Configuring PostgreSQL connection
  postgresql:
    host: localhost
    port: 5432
    name: enotbannerscreator
    user: admin
    password: enotbannerscreator
    params:
      - 'autoReconnect=true'
      - 'useSSL=DISABLED'

  # Configuring SQLite connection
  sqlite:
    file: database.db
```

## Supported databases
| Database   | Description                                                                                                                                  |
|------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| SQLite     | Local database, used by default. The data is stored in the database.db file in the plugin folder                                             |
| MySQL      | Open-source relational database management system (RDBMS)                                                                                    |
| PostgreSQL | Also known as Postgres, is a free and open-source relational database management system (RDBMS) emphasizing extensibility and SQL compliance |
