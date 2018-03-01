Timesketch has support for Vagrant. This is a convenient way of getting up and running with Timesketch development, or just to test Timesketch.

1. Install VirtualBox for your operating system 
2. Install Vagrant for your operating system
3. Clone the Timesketch repository
4. Create your Timesketch box

### Install VirtualBox
Follow the official instructions [here](https://www.virtualbox.org/wiki/Downloads)

### Install Vagrant
Follow the official instructions [here](https://www.vagrantup.com/docs/installation/)

### Clone Timesketch
    git clone https://github.com/google/timesketch.git

### Create Timesketch Vagrant box
    cd timesketch/vagrant
    vagrant up

#### Windows 10 notes: enabling virtualization

It can happen that your Windows machine has virtualization disabled in BIOS. In this case you will get an error and won't be able to proceed to next step.
To enable:
1. Reboot your machine and press F10/F2 to enter BIOS.
2. Go to CPU Settings.
3. Look for Virtualization options.
4. Enable, save and boot the machine.
5. Retry
    vagrant up

Once the installation process is complete:

    vagrant ssh
    tsctl runserver -h 0.0.0.0

### Access Timesketch
* Got to: http://127.0.0.1:5000/
* Login: spock/spock

### How to test your installation
1. You can now create your first sketch by pressing the green button on the middle of the page
2. Add the test timeline under the [Timeline](http://127.0.0.1:5000/sketch/1/timelines/) tab in your new sketch
3. Go to http://127.0.0.1:5000/explore/ and have fun exploring!

## Development
The Timesketch source is installed in development mode (using pip install -e ..) so you can use your favourite text editor to edit the source code and it will be automatically reflected in your Vagrant box.


