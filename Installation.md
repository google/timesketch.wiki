This installation guide is based on Ubuntu 16.04LTS Server edition.

**NOTE: With this release (2016.7) we are not supporting using SQLite as the backend database anymore. This is due to difficulties with schema migrations.  Please move over to PostgreSQL instead. If you need to upgrade an already deployed Timesketch installation please reach out to the user list for help. New documentation on how to migrate will be up as soon as possible.**

#### Install Ubuntu
Follow the installation guide for Ubuntu and install the base system.
After the installation is done, login and update the system.

    $ sudo apt-get update
    $ sudo apt-get dist-upgrade

#### Install Elasticsearch

Install Java (Elasticsearch is written in Java)

    $ sudo apt-get install openjdk-8-jre-headless

Add the official package repository for Elasticsearch

    $ sudo wget -qO - https://packages.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
    $ echo "deb https://packages.elastic.co/elasticsearch/2.x/debian stable main" | sudo tee -a /etc/apt/sources.list.d/elasticsearch-2.x.list
    $ sudo apt-get update

Finally install Elasticsearch:

    $ sudo apt-get install elasticsearch

**Configure Elasticsearch**

This is up to your specific environment, but if you run elasticsearch on the same host as Timesketch you should lock it down to only listen to localhost.
The configuration for Elasticsearch is located in /etc/elasticsearch/elasticsearch.yml

You need to deploy two Groovy scripts. Copy the following two files to /etc/elasticsearch/scripts/:

    https://raw.githubusercontent.com/google/timesketch/master/contrib/add_label.groovy
    https://raw.githubusercontent.com/google/timesketch/master/contrib/toggle_label.groovy

Make sure that Elasticsearch is started on boot:
    
    sudo update-rc.d elasticsearch defaults

#### Install PostgreSQL

    $ sudo apt-get install postgresql
    $ sudo apt-get install python-psycopg2

**Configure PostgreSQL**

    $ vim /etc/postgresql/9.3/main/pg_hba.conf

Configure PostgreSQL to allow the timesketch user to authenticate and use the database:

    local   all             timesketch                              md5

Then you need to restart PostgreSQL:

    $ /etc/init.d/postgresql restart

#### Install Timesketch

Now it is time to install Timesketch. First we need to install some dependencies:

    $ apt-get install python-pip python-dev libffi-dev

Then install Timesketch itself:

    $ sudo pip install timesketch

**Configure Timesketch**

Copy the configuration file to /etc and configure it. The file is well commented and it should be pretty straight forward.

    $ sudo cp /usr/local/share/timesketch/timesketch.conf /etc/
    $ sudo chmod 600 /etc/timesketch.conf

Generate a secret key and configure SECRET_KEY in /etc/timesketch.conf

    $ openssl rand -base64 32

Create SQL database user and database:

    $ sudo -u postgres createuser -d -P -R -S timesketch
    $ sudo -u postgres createdb -O timesketch timesketch
    
In the timesketch.conf file, edit the follwing using the username and password you used in the previous step:

    SQLALCHEMY_DATABASE_URI = u'postgresql://<USERNAME>:<PASSWORD>@localhost/timesketch'

Add the first user

    $ tsctl add_user -u <username>

Start the HTTP server (**NOTE: This is unencrypted. Use SSL for production deployments**):

    $ tsctl runserver -h 0.0.0.0 -p 5000

Go to http://<SERVER IP>:5000/