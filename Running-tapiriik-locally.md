### (the cool-kids way)

## Installation

1. Install [Vagrant](http://www.vagrantup.com)
2. Check out the tapiriik repo (the compressed archive will not do)
3. From the repo root, run `vagrant up`
4. Wait while a few hundred megabytes of virtual machine goodness is downloaded
5. Take some time to customize the `local_settings.py` file created in `tapiriik/`. You'll need to fill in the API keys for services you wish to connect to.

## Startup

1. Start the Django development server

   ```
   vagrant ssh
   python /vagrant/manage.py runserver 0.0.0.0:8000
   ```

2. Marvel at your shiny new instance of tapiriik available at `http://localhost:8000`
3. If you want to run synchronizations, you'll need to run a synchronization worker:

    ```
    vagrant ssh
    cd /vagrant/
    python ./sync_worker.py
    ```