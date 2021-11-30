**NOTE:** If you are pulling and pushing from GitHub, then you will need to first delete migrations/ folder first and drop all tables in the database then do the following

```bash
flask db init
flask db migrate
flask db upgrade
flask seed run
```