# Setting Up

## Router
In order for
## Raspberry Pi
### Flash SD Card
On OSX, open `terminal` and:

1. Insert SD card into computer
2. check which drive is: `diskutil list`. For example, `/dev/disk1`. It should be the disk listed with the same capacity as your SD card.
3. Unmount the disk: `diskutil unmountDisk /dev/disk`
4. Copy the Raspbian image over:

```
sudo dd bs=1m if=./2017-09-07-raspbian-stretch-lite.img of=/dev/rdisk1
```

### Enable SSH (not necessary if using monitor and keyboard)
Create a file on the SD card (will be mounted after the above step under the name `boot`) called `ssh`. If running on OSX these commands will likely work:

```
cd /Volumes/boot
touch ssh
```

This will create an empty file (with the tool `touch`). When this memory card is booted, the operating system (OS) will see the file, turn on `SSH` and then delete the file. Now you will be able to SSH into the PI (as long as it is on the same network as another computer) with the commands:

```
ssh pi@raspberrypi.local
```

It will prompt you for a password: `raspberry`

### Expand RPi Filesystem
The image put on the SD card will only give the PI minimal disk space for the filesystem. This can easily be fixed by running:

```
sudo raspi-config
```

And, in the menu, selecting `7 - Advanced Options` and then `A1 - Expand Filesystem`.

## Make Journald Volatile (optional)
Writing to the SD card will slowly destroy it. The `hueComposer` software does not write to disk however there are some services on the Pi which do on a regular basis. e.g. logging. Logging can be moved to volatile memory instead of writing to the disk.

There are two ways to do this:

### tmpfs for logs
Add this line to `/etc/fstab`:

```
tmpfs /var/log tmpfs defaults,noatime,nosuid,mode=0755,size=100m 0 0
```

This will make the `/var/log` directory (where all the logs are stored) temporary (in RAM). This is the most effective way to reduce the logfiles there may be other services writing logs to disk (although I'm not actually sure).

The log files for `hueComposer` are set to be saved at `/var/log` (not yet!!!!)

### Set JournalD
This is likely to be effective enough.

Edit `/etc/systemd/journald.conf` so that under the [Journal] section it says:

```
Storage=volatile
```

Reboot the system or run `sudo systemctl restart systemd-journald`.

### Get `hueComposer` software
There are two easy ways to get this software.

#### SSH
[WRITE ME!]
#### USB Stick
[WRITE ME!]

### Get PIP software
Copy `get-pip.py` file over to raspberry pi (again, either with SSH or )
sudo python get-pip.py
NEED TO GET ALL SOFTWARE to Install on PI as part of the package (in case no package sources?)
LOCK A RELEASE!

### Install Python dependencies
First, install `python-dev`:

```
sudo apt-get install python-dev -y
```

##### Scipy and Numpy
```
sudo apt-get install -y python-scipy
```

##### libjpeg (for PILLOW Python library)
```
sudo apt-get install libjpeg-dev -y
```

Next, go to `hueComposer` directory (copied over in step #) and run:

```
sudo pip install --no-cache-dir -r requirements.txt
```

And then try again.

This will automatically find the dependencies for Python listed in `requirements.txt` and install them.

#### Get OMXPlayer
OmxPlayer is used for playing sound.

```
sudo apt-get install -y omxplayer
```

### SystemD
Copy the `systemd` into correct spot

```
sudo cp ~/hueComposer/systemd/hueComposer.service /etc/systemd/system
```

then enable it

```
sudo systemctl daemon-reload
sudo systemctl enable hueComposer
```

Now the code will attempt to start at boot.

### Connecting Hue Base
When the Pi boot, immediately push the base station button. This will create a config file at `/.python_hue`. 

Run:

```
cat /home/pi/.python_hue
```

This will print out a `username`. Copy this username and use it to replace the `username` in the file `/home/pi/imgs/config.yml`. This will ensure the code knows the credentials to use the hue.