The second task is to write a shell script (to run on the Bourne shell) that allows a user to view, 
add, or delete a setting in a configuration file **(config.txt)** that contains settings in the  form 
**variable=value**. The following is an example of such configuration file:

```
HOME=/home/abc
HOST=alacritas
HOSTTYPE=sun4
LOGNAME=abc
OSTYPE=linux
PATH=/usr/dt/bin:/usr/openwin/bin:/bin:.
PS1=$ 
PS2=> 
SHELL=/usr/bin/tcsh
TZ=Australia/Tasmania
USER=abc
VENDOR=sun
EDITOR=joe
```
Your script for this task must be named **setting.sh**. For ease of use, your script must present a 
menu of operations that a user may choose from. After the user makes a selection and that the selected operation has been completed,  the menu must be displayed again so that the user can make another selection. Validation check on user inputs is required  (see the following sample output about this). In the beginning of your script you need to check to see whether the required configuration file **(config.txt)** actually exists under the current directory  (if not,  your script displays a message and then exits).
### sample	output

