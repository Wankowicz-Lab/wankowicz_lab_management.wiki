Steps to get access to Whitney/Everest/Matterhorn, our workstations

* Open a web browser to https://structbio.vanderbilt.edu/useradd
 login: sbrequest
 password: welcomevsb
* Fill out the form completely. Request a password that is at least 8 characters in length, has one number, and has one capitalized letter and is NOT the same as your Vanderbilt University e-password. Leave the shell as tcsh. Under the Email section fill in item #1 with your Vanderbilt email address, leave #2 blank.
* For the associated lab, choose (or type in other) Wankowicz Lab.
If you have an office addr and phone # please put that information into the fields. The home phone # is optional.
* Click 'Continue' at bottom.
* Check your information and once verified, click 'Submit' to send this.

Once you get a confirmation mail that your username has been created, you can log onto the workstation using `ssh username@whitney.csb.vanderbilt.edu` (you can replace whitney with the workstation you want to log into) and use your vunet ID password to log in.

The workstations are also connected to the dors file management system on accre, so you can access dors by `cd dors/wankowicz_lab`

The shell might initialize with csh (check this), while we work with bash for most of our scripts. So, to change your shell to bash (if needed) run:

`setenv SHELL /bin/bash && exec /bin/bash --login`

The above is a temporary fix. Let Stephanie or Vratin know that you have access to Whitney and we can ask the sys-admin to change your system to bash. 

Mail [support@csb.vanderbilt.edu](mailto:support@csb.vanderbilt.edu) for any issues.
