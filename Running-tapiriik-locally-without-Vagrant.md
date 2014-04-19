### Thing's you'll need
* A computer (*nix preferred, but I've gotten it working on Windows too)
* libxslt-dev + libxml2-dev **OR** a working install of the Python `lxml` package
* MongoDB >=2.4
* Python >=3.2 (with pip, of course)

### Setup
1. Clone the repository to a directory of your choice (due to an unfortunate dependency that I should fix, the tarball won't work)
2. *(optional, but recommended)* Create a virtualenv (e.g. `virtualenv tap-env`) and activate it (e.g. `source tap-env/bin/activate`) so we can keep our packages under control
3. Install the requirements via pip - `pip install -r requirements.txt`

### The all-important `local_settings.py`
Create a file called `local_settings.py` alongside `settings.py`, using the following as a template:

	RUNKEEPER_CLIENT_ID="####"
	RUNKEEPER_CLIENT_SECRET="####"

	DROPBOX_FULL_APP_KEY = "####"
	DROPBOX_FULL_APP_SECRET = "####"

	DROPBOX_APP_KEY = "####"
	DROPBOX_APP_SECRET = "####"

	STRAVA_CLIENT_SECRET = "####"
	STRAVA_CLIENT_ID = "####"
        
    RWGPS_APIKEY = "####"

* You'll need to attain your own API credentials for the services which require them (Strava, Dropbox, RideWithGPS, and RunKeeper). If you don't need to connect to these services, just leave the template unchanged (the file must still exist).
* tapiriik uses two different credential sets for Dropbox, one for `Apps/` folder access and another for full access. You can just use the same credentials in both places

### Timezone database initialization

While synchronization is possible without the timezone database being populated, there may be errors in synchronized activities' times. Follow the instructions in `tz_ingest.py` to populate the database.

### Startup
1. Start `mongod`
2. Run `python manage.py runserver` to start the web interface - you should now be able to navigate to [localhost:8000](http://localhost:8000) and marvel at your very own copy of tapiriik.com
3. Run `python ./sync_worker.py` to start a synchronization worker (otherwise you'll only ever see "Queueing to Synchronize," and we know how fun *that* is)

### Notes on running locally
* [The built-in diagnostics area](http://localhost:8000/diagnostics/) has a bunch of useful tools for administrating your local copy of tapiriik. I will leave the discovery of the various functionality as an exercise for the reader.
* To get your user ID, shift-click on the tapiriik logo, or click the email link at the bottom of the page (just like the production site, you have to be connected to >=1 service). You can use this to check out details of your specific account by visiting `localhost:8000/diagnostics/user/YOUR_USER_ID`
* Automatic synchronization is currently tied to the payment subsystem - just head to `auth/_init_.py` and make `HasActivePayment(user)` always return True
* You'll need to change the Strava OAuth return URL (the `redirect_uri` parameter of `UserAuthorizationURL` in strava.py) to match what your API credentials are set up for. Unfortunately (last time I checked) they don't allow localhost, so you may need to send the OAuth return to a different URL and manually replay said request against localhost.

### Why does Service X appear/not appear when running locally?
 * Some services are in the codebase but hidden on [tapiriik.com](https://tapiriik.com) because they are incomplete or not currently functional.
 * Some sites require that I not make their integration code open-source (they live in the `private.tapiriik...` modules). If you wish to integrate with these services, please contact them directly.