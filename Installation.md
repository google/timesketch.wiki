This installation guide is based on Ubuntu 14.04LTS.

#### Install Elasticsearch

Install Java (Elasticsearch is written in Java)

    $ sudo apt-get install openjdk-7-jre-headless

Install the downloaded Elasticsearch DEB

**NOTE: Elasticsearch version 2.x is NOT yet compatible with Timesketch. We are working on it, but for now please install the latest 1.x release.**

Currently, 1.7.2 is the latest 1.x release:
https://www.elastic.co/downloads/past-releases/elasticsearch-1-7-2

    $ sudo dpkg -i elasticsearchXXX.deb

**Configure Elasticsearch**

This is up to your specific environment, but if you run elasticsearch on the same host as Timesketch you should lock it down to only listen to localhost.
The configuration for Elasticsearch is located in /etc/elasticsearch/elasticsearch.yml

You need to enable Groove scripting. Add the following line at the end of elasticsearch.yml:

    script.groovy.sandbox.enabled: true    
 
Make sure that Elasticsearch is started on boot:
    
    sudo update-rc.d elasticsearch defaults

#### Install Timesketch

    $ apt-get install python-pip python-dev libffi-dev
    $ sudo pip install timesketch
    $ sudo cp /usr/local/share/timesketch/timesketch.conf /etc/

**Configure Timesketch**

Generate a secret key and configure SECRET_KEY in /etc/timesketch.conf

    $ openssl rand -base64 32

**In the timesketch.conf file, edit the follwing:**    
Choose where to store your database, e.g. SQLite:

    SQLALCHEMY_DATABASE_URI = u'sqlite:////var/lib/timesketch/timesketch.db'

Configure where your Elasticsearch server is reachable:

    ELASTIC_HOST = u'127.0.0.1'
    ELASTIC_PORT = 9200

Add user to Timesketch, run this on the command line:

    $ tsctl add_user -u <username>

**Add the first user and start server**

Start the HTTP server:

    $ tsctl runserver -h localhost -p 5000

Go to http://localhost:5000/