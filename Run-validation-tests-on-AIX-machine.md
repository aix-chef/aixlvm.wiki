# AIX prerequisite 
AIX machine to run validation tests for Chef LVM must be have 5 disks:
* hdisk0:file system of the OS - size=16Gb - assign to 'rootfs' volume group
* hdisk1 to hdisk4: small blank disks - size=4Gb

# Chef install
Chef for AIX must be installed.
=> https://downloads.chef.io/chef-client/aix/
* Download 'bff' file
* launch command `inutoc .`
* launch command `installp -aXYgd . ALL`

# Extract GIT
Use a working folder <workdir> on the AIX machine.   
Use GIT command:   
`git clone git@github.com:aix-chef/aixlvm.git`

New directory 'aixlvm' are created on <workdir>.

# Run tests
use <workdir> like current directory.   
Launch the command:   
`./aixlvm/tests/test_chef_recipe.sh`

# Tests explaining
6 steps are present on this validation tests.
## Run unittest for LVM
Launch all LVM unit tests.  
In first, there are few specific AIX tests.   
After that, there are lot of business tests, decoupling of OS by using a simulation layer.
## Prepare tests cookbook
The script prepare and configure a tests cookbook
## Initial LVM for test
The script initial current disk to have an control state of LVM before test.
## Run test cookbook
Using 'chef-solo' command to validate the test cookbook on AIX
## Check LVM
Check result of Chef action.
## Clean
Clean LVM