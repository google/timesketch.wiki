This installation guide is based on Ubuntu 14.04LTS.

#### Install Elasticsearch

Download the DEB from the official site:
https://www.elastic.co/downloads/elasticsearch

Install Java (Elasticsearch is written in Java)

    $ sudo apt-get install openjdk-7-jre-headless

Install the downloaded Elasticsearch DEB

    $ sudo dpkg -i elasticsearchXXX.deb

**Configure Elasticsearch**

This is up to your specific environment, but if you run elasticsearch on the same host as Timesketch you should lock it down to only listen to localhost.
The configuration for Elasticsearch is located in /etc/elasticsearch/elasticsearch.yml

You need to enable Groove scripting. Add the following line at the end of elasticsearch.yml:

    script.groovy.sandbox.enabled: true    
 
#### Install Timesketch

    $ apt-get install python-pip python-dev git
    $ git clone https://github.com/google/timesketch.git
    $ cd timesketch
    $ sudo pip install .
    $ sudo cp timesketch.conf /etc/

**Edit timesketch.conf**

Generate a secret key and configure SECRET_KEY in /etc/timesketch.conf

    $ openssl rand -base64 32
    
Choose where to store your database, e.g. SQLite:

    SQLALCHEMY_DATABASE_URI = u'sqlite:////var/lib/timesketch/timesketch.db'

Configure where your Elasticsearch server is reachable:

    ELASTIC_HOST = u'127.0.0.1'
    ELASTIC_PORT = 9200

Add user to Timesketch:

    $ tsctl add_user -u <username>

**Add the first user and start server**

Start the HTTP server:

    $ tsctl runserver

Go to http://localhost:5000/