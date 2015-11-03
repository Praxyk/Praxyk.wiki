### API-Server Config#

The Praxyk API is hosted on a single main server as a Flask application. All requests to `api.praxyk.com` will be forwarded to this server to be handled.

#### Requirements
On a fresh Ubuntu 14.04 x64 instance, use the following install script to setup the server environment.

```sh
sudo apt-get update
sudo apt-get install git build-essential python-pip vim tmux
sudo apt-get install python-pip mysql-client python-sqlalchemy python-m2crypto
sudo pip install flask flask-security flask-httpauth flask-restful
sudo pip install flask-bcrypt, rom
sudo pip install Flask-JWT
sudo pip install flask-user flask-rq
sudo pip install Flask-Login==0.2.11 # super hacky, later versions break compat. with flask-security
                                     # by changing some methods to members.
sudo pip install flask-cors
sudo pip install --upgrade stripe
sudo apt-get install redis-server redis-tools python-redis
```

### Live Server Requirements
To run the Flask App on Port 80 using an Apache2 server install the two items below.

```sh
sudo apt-get install apache2
sudo apt-get install libapache2-mod-wsgi
```

#### Setup Development Server
All of the code needed to run the API server is under the `/praxyk/api/` directory, but the config files needed to actually access the databases and other services are not located in the repository. Ask a team member for these config files if you need them.

Start by getting the most recent API code.
```sh
git clone -b api https://github.com/jhallard/praxyk
```

Go into the `api` directory, and launch the Flask app.
```sh
cd praxyk/api/
./api_server.py --local
> Running on 127.0.0.1:5000
```

The above command launches the app on `localhost`, to expose the API to the external world simply don't give the `--local` flag. Note that running the app this way will always cause it to be on port 5000. To have it run in production mode (port 80 on apache2 server), see two sections below.

#### Update Dev Server Code
On the Praxyk API server, if you want to pull the newest code you can run the `~/update_api_server` script (it's already on the server). The script is given below : 

```sh
#!/usr/bin/bash
mv ~/praxyk-api ~/praxyk-api-bak
git clone -b api https://github.com/jhallard/praxyk ~/praxyk-api
cd ~/praxyk-api/api
```


### Setting up the Production Server
TODO 