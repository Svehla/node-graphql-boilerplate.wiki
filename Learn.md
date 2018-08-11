## `.env` and what it does
The environment variables file, is place, where you define 'metadata' of your project, classicaly `PORT` at which your project runs or JWT secret. The main advantage is that, you dont have to search through your code, when you want to change some aspect.

Quick explanation for some of them:
### `ENVIROMENT` - defines the case project is run.
Typically there are three possible values:
* `development` - this is what you'll see the most. Hot-reloading, lint warnings & errors etc.
* `test` - tests are being run, at the end, runtime should close itself.
* `production` - final stage of project, errors & warnings should be neutralized, safety enforced.
### `JWT_SECRET` - string that JWT uses for validation.
* Should be unique and secret 🦄.

### Naming convention
Same as consts - all uppercase, spaces substituted for underscores.

### `cross-env`
Tool, so we can change ENV variable, when starting scripts.
