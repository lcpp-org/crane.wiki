**Step 1.** Install the [MOOSE](http://mooseframework.org/) development environment (click on 'Getting Started' at the following link and follow the instructions),

`http://mooseframework.org/`

After installing MOOSE, make sure you have the following folder on your local machine containing MOOSE

`~/projects`

**Step 2.** After installing the MOOSE environment, execute the following commands:

`cd ~/projects`

`git clone https://github.com/lcpp-org/crane`

`cd crane`

`make -jn` 

where `n` is the number of logical processors on your computer. 

**Step 3.**
Run tests to make sure CRANE is installed properly. 

`./run_tests`

If all the tests pass, CRANE has been successfully installed. 

Installation has been successfully tested on the following Operating Systems: 
* Ubuntu 16.04
* Ubuntu 18.04
* Ubuntu 20.04
* Mac OS 10.13
