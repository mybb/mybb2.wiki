# Setup the Development Environment

* Install and setup a [Homestead environment](http://laravel.com/docs/5.0/homestead).
* Configure your Homestead environment to point `mybb2.dev` to `/home/vagrant/Code/mybb2/public`.
* Add `mybb2.dev` to your machine's `/etc/hosts` file.

# Install a Development Copy of MyBB 2.0

1. Downloading Updates
```sh
apt-get update
apt-get upgrade
```
2. Installing Essential Packages
```sh
apt-get install build-essential
```

3. Clone the repository under `/home/vagrant/Code/` inside the Homestead environment.

    ```shell
    $ git clone git@github.com:mybb/mybb2.git
    ```

4. Give write permissions to the `storage/` directory.

    ```shell
    $ chmod -R 777 storage/
    ```

5. Install Composer dependencies.

    ```shell
    $ composer install
    ```

6. Create your environment file and edit it accordingly. In a default Homestead environment you can leave the copy untouched and everything will work right out of the box.

    ```shell
    $ cp .env.example .env
    $ vim .env
    ```

7. Publish assets by packages

   ```shell
   $ php artisan vendor:publish
   ```

8. Install migrations table and run migrations.

    ```shell
    $ php artisan migrate:install
    $ php artisan migrate
    ```

9. Add Debug Data (aka Seeds)

   ```shell
   $ php artisan db:seed
   ```