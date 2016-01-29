# Setting up the directories
1. `mkdir hris`
2. `cd hris`

# Setting up the back-end (http://api.hris.dev)
1. `git clone https://github.com/bkintanar/HRis api`
2. `cd api`
3. `git checkout api/develop` # Switch to api/develop branch
4. `composer install`
5. create an `.env` file. # Please see [Sample .env file](Sample-.env-file) for guide
6. `php artisan migrate --seed`
7. `sudo chmod -R 777 storage`
8. `sudo chmod -R 777 bootstrap/cache`

# Setting up the front-end (http://web.hris.dev)
1. `git clone https://github.com/bkintanar/HRis web`
2. `cd web`
3. `git checkout web/develop` # Switch to web/develop branch
4. `npm install`
5. `bower install`
6. `gulp`

#### Note
- Please check the [Sample vhost entries](Sample-vhost-entries) for vhost settings.
- You might need the necessary `/etc/hosts` entries for both `api.hris.dev` and `web.hris.dev`
- API documentation can be found in `http://api.hris.dev/api-docs`
- Main website can be accessed in `http://web.hris.dev/`