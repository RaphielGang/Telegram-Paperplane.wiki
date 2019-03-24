# Heroku First Configuration

> Make sure to generate a session file, by running windows_startup_script.py on your Local PC (if you're running Windows), Run the module on Python if you're runnning Linux or TermUX before deploying it on Heroku.

For using Heroku CLI on termux, please Google on it.
- Make sure you followed the instruction to setup the config file/ENV variables.
- If you need Database Commands, provision a heroku postgres instance.
- Push you bot along with `config.env` and `userbot.session` with the heroku cli, you need `git add -f` to add both of them.
- Deploy the userbot container by executing `heroku stack:set container -a APPNAME`