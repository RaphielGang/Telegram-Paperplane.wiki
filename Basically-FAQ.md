# No-SQL Shows up when I do configured database!

Try to check if: 

 1. Your config is incorrect
 2. Make sure in config.env, It must have DATABASE_URL. If you have DB_URI or DATABASE_URI please change it to DATABASE_URL
 3. You're entered invalid database url


You could also try local database host!
Depending on your distro, install `sqlite` package 
and use `DATABASE_URL = 'sqlite:///userbotdb'` in config.env