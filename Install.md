**Step 1.** Install the [MOOSE](http://mooseframework.org/) development environment (click on 'Getting Started' at the following link and follow the instructions),

`http://mooseframework.org/`

After installing MOOSE, double check of having the following folders on your local machine containing MOOSE

`~/projects`

**Step 2.** After installing the MOOSE environment, execute the following commands in the directory above your MOOSE directory:

`cd ~/projects`

`git clone https://github.com/lcpp-org/crane`

`cd crane`

`make -jn` 

where `n` is the number of logical processors on your computer. 