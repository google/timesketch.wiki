### Enable uploading and processing of Plaso storage files

With the release of Timesketch 2015.7 came the possibility to enable a upload feature of Plaso storage files. To enable this you need to do a couple of things.

**Install Redis**

    $ sudo apt-get install redis-server

**Configure Timesketch** (/etc/timesketch.conf)

    UPLOAD_ENABLED = True
    UPLOAD_FOLDER = u'/path/to/where/timesketch/can/write/files'
    CELERY_BROKER_URL='redis://127.0.0.1:6379',
    CELERY_RESULT_BACKEND='redis://127.0.0.1:6379'

**Run a Celery worker process**

    $ celery -A timesketch.lib.tasks worker --loglevel=info

Read on how to run the Celery worker in the background over at the [official Celery documentation](http://celery.readthedocs.org/en/latest/tutorials/daemonizing.html#daemonizing).