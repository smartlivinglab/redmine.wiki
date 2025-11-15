# ⚙️ Redmine Installation and Configuration

The (`redmine_main.sh`) script installs **Redmine version 6.0.3** on a Debian/Ubuntu system, using **Ruby 3.3.0** compiled from source, backed by a **MySQL** database, and served by **Apache** with **Passenger**.

## 📝 Configuration Variables

Before running the script, review and potentially modify these variables at the top of `redmine_main.sh`:

| Variable | Default Value | Description |
| :--- | :--- | :--- |
| `REDMINE_VERSION` | `6.0.3` | The version of Redmine to install. |
| `RUBY_VERSION` | `3.3.0` | The version of Ruby to compile. |
| `MYSQL_DB` | `redmine` | Database name. |
| `MYSQL_USER` | `redmine` | Database username. |
| `MYSQL_PASSWD` | `toor` | Database password. **(Change this)** |
| `REDMINE_DIR` | `/var` | Base directory for the installation (`/var/redmine`). |

---

## 🚀 Installation Steps

The following steps are executed by the `redmine_main.sh` script.

### 1. Install System Dependencies

The script ensures necessary compilers, libraries, the MySQL server, Apache, and the Passenger module are installed.

```bash
# Install essential packages, build tools, database libs, image libs, and Apache/Passenger
sudo apt-get install -y sudo vim build-essential libyaml-dev \
	default-mysql-server default-mysql-client libmariadb-dev \
	imagemagick libmagickwand-dev \
	apache2 libapache2-mod-passenger \
	ruby ruby-dev bundler
```

### 2. Disable IPv6 (Optional)

To ensure consistent network behavior (often required in older setups), the script disables IPv6 for all network interfaces.

```bash
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1
```

### 3. Install Ruby from Source

If you don't want to install the **apt `ruby` packages** from the first step, just compile from sources. The specified Ruby version (`$RUBY_VERSION`) is downloaded, compiled, and installed system-wide.

```bash
# Download and extract Ruby
wget [https://cache.ruby-lang.org/pub/ruby/3.3/ruby-$RUBY_VERSION.tar.gz](https://cache.ruby-lang.org/pub/ruby/3.3/ruby-$RUBY_VERSION.tar.gz)
tar xzf ruby-$RUBY_VERSION.tar.gz
rm ruby-$RUBY_VERSION.tar.gz

# Configure, make, and install Ruby
cd ruby-$RUBY_VERSION/
./configure
make
sudo make install
cd .. & rm -rf ruby-$RUBY_VERSION.tar.gz
```

### 4. Configure MySQL Database

A dedicated database (`$MYSQL_DB`) and user (`$MYSQL_USER`) are created for Redmine, and necessary permissions are granted.

```bash
sudo mysql -e "CREATE DATABASE $MYSQL_DB CHARACTER SET utf8mb4; 
    CREATE USER '$MYSQL_USER'@'$MYSQL_HOST' IDENTIFIED BY '$MYSQL_PASSWD'; 
    GRANT ALL PRIVILEGES ON $MYSQL_DB.* TO '$MYSQL_USER'@'$MYSQL_HOST'; 
    FLUSH PRIVILEGES; EXIT;"
```

### 5. Deploy Redmine Files

Redmine is downloaded, extracted to `$REDMINE_DIR/redmine`, and the database configuration file is created.

```bash
# Download and extract Redmine
cd $REDMINE_DIR
sudo wget [https://www.redmine.org/releases/redmine-$REDMINE_VERSION.tar.gz](https://www.redmine.org/releases/redmine-$REDMINE_VERSION.tar.gz)
sudo tar xf redmine-$REDMINE_VERSION.tar.gz
sudo rm redmine-$REDMINE_VERSION.tar.gz
sudo mv redmine-$REDMINE_VERSION redmine

# Create config/database.yml for the production environment
echo "production:
  adapter: mysql2
  database: $MYSQL_DB
  host: $MYSQL_HOST
  username: $MYSQL_USER
  password: $MYSQL_PASSWD
  encoding: utf8mb4
  variables:
    transaction_isolation: \"READ-COMMITTED\"
" | sudo tee $REDMINE_DIR/redmine/config/database.yml 1>/dev/null
```

### 6. Set Permissions and Install Gems

Permissions are set to allow the web server user (`www-data`) and the current user to access the `redmine` directory. Required Ruby gems are installed via Bundler.

```bash
# Set ownership and permissions
sudo chown -R www-data:$USER $REDMINE_DIR/redmine/
sudo chmod -R 775 $REDMINE_DIR/redmine/

# Install Bundler and Redmine gems
cd $REDMINE_DIR/redmine/
sudo gem install bundler
bundle config set without "development test"
sudo bundle install
```

### 7. Initialize Database and Application

The application's secret token is generated, and the database schema is created via migration.

```bash
sudo bundle exec rake generate_secret_token
sudo RAILS_ENV=production bundle exec rake db:migrate
```

### 8. Configure Apache Virtual Host

A new virtual host configuration is created for Redmine, running under the **redmine.plan.eu** domain and using the Passenger module.

```bash
# Configuration written to /etc/apache2/sites-available/redmine.conf
echo "<VirtualHost *:80>
    ServerName redmine.plan.eu
    ServerAdmin banica@redmine.plan.eu
    DocumentRoot $REDMINE_DIR/redmine/public

    <Directory \"$REDMINE_DIR/redmine/public\">
        Allow from all
        Require all granted
        Options -MultiViews
    </Directory>

    ErrorLog $APACHE_LOG_DIR/redmine_error.log
    CustomLog $APACHE_LOG_DIR/redmine_access.log combined

    PassengerRuby /usr/bin/ruby
</VirtualHost>" | sudo tee /etc/apache2/sites-available/redmine.conf
```

### 9. Enable Site and Restart Apache

The Passenger module and the new site are enabled, the default site is disabled, and Apache is restarted to load the Redmine application.

```bash
sudo a2enmod passenger
sudo a2ensite redmine
sudo a2dissite 000-default
sudo systemctl restart apache2
```