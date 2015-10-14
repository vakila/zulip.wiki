Start VM: `vagrant up`

Get into SSH: (from [Zulip README](https://github.com/zulip/zulip))
~~~
vagrant ssh -- -L9991:localhost:9991
# Now inside the container
cd /srv/zulip
source /srv/zulip-venv/bin/activate
./tools/run-dev.py --interface=''
~~~

Get out of SSH: `exit`

Shut down VM: `vagrant halt`