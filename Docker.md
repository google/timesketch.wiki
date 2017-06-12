# Docker

Timesketch has support for Docker. This is a convenient way of getting up and running.

**NOTE: Upload feature is not yet supported. This needs Redis and Celery containers. PR welcome :)**

### Install Docker
Follow the official instructions [here](https://www.docker.com/community-edition)

### Clone Timesketch
    $ git clone https://github.com/google/timesketch.git

### Build and start the Docker container
    $ docker-compose build
    $ docker-compose up

### Access Timesketch
* Got to: http://127.0.0.1:5000/
* Login: admin/admin

### How to test your installation
1. You can now create your first sketch by pressing the green button on the middle of the page
2. Add the test timeline under the [Timeline](http://127.0.0.1:5000/sketch/1/timelines/) tab in your new sketch
3. Go to http://127.0.0.1:5000/explore/ and have fun exploring!