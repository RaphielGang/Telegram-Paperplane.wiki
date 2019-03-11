Userbot setup on termux:

- **REQUIRED:**

`pkg install clang curl python python-dev postgresql-dev libcrypt-dev libffi-dev openssl-dev libxml2-dev libxslt-dev libjpeg-dev libjpeg-turbo-dev ndk-sysroot make`

- **OPTIONAL (Only if you are not planning to use any external DB. Also you can omit this if you don't plan of using a DB at all)**

`pg_ctl -D $PREFIX/var/lib/postgresqlstart`


`createdb <DBNAME>`


`createuser <USER>`


`psql <DBNAME> -h 127.0.0.1 <USER>`

- **Installing Requirements:** `pip3 install -r requirements.txt`

- **Finally Run it now:** `python3 -m userbot