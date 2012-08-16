Welcome to the Rainmaker wiki!

# Roadmap #
* Support for multiple sync backends
-csync
-rsync
-unison

* Client installer (CLI):
- Pick local root
- Pick sync type (Only unison for now)
- Hope to one day also support:
- - rsync
- - csync
- - *With options to have rainmaker manage conflicts and integrate with a server
- Enter server address

example:

~~~
# Ask questions if not all of the information is given
python rainmaker.py -t unison -c -p 22 -i /home/hattb/.ssh/rainmaker_rsa.pub --local /home/hattb/sync --remote 192.168.1.9/rainmaker
# Create profiles in .rainmaker and .unison directories
~~~
* Client installer (GUI/qt4):

