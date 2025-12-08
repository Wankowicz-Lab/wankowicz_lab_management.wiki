SBGrid allows each lab member access to various software and bioinformatics tooling. To get started you will first need to request access.

# Getting SBGrid (Mac)

Submit your registration here <https://sbgrid.org/registration/register/>. You can also find additional information on the wiki <https://sbgrid.org/wiki/client_install>.

You will receive an e-mail once your request is approved, with the download and log in details. Once you've downloaded SBGrid, you should be able to see a GUI that you can log into. This is where you download all the required software locally.

# SBGrid on Everest

SBGrid associated software can be installed and accesses (CCP4 importantly) on Everest. Activate it using `source /programs/sbgrid.shrc`.

# Installing Coot (Mac)

Coot allows us to visualize and process electron density maps and other crystallographic data files. 

* Install coot on SBGrid. (Install and then apply tasks in the task bar)
* Run `sudo /usr/bin/curl -k https://sbgrid.org/wiki/downloads/synthetic.conf -o /etc/synthetic.conf` in your terminal (you'll need to enter your mac password here)
* Reboot your computer
* Run `source /programs/sbgrid.shrc` in your terminal
* You should now be able to launch coot by just typing `coot` in your terminal