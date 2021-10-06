```bash
flask db init
flask db migrate
flask db upgrade
```
Note: It is likely a good idea to drop your current rows before running the seeders.
For development, you should only need to seed once.  If you need more data, run your own queries due to conflicts with clients-listings. 

Run seeders (Order Matters):
```bash
cd seeds
flask seed run UsersSeeder
flask seed run ClientsSeeder
flask seed run ListingsSeeder
```