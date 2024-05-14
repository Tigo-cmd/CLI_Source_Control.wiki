

# Welcome to the CLI_Source_Control wiki!

***

### This new tool is gonna help speed up your projects and command line control you'd never regret using it... It is called [command line source control](https://github.com/Tigo-cmd/CLI_Source_Control) I'll be documenting how to use the tool in your terminal/tty it's very easy to use and saves you all the stress and repetitive tasks it is written in python and handles committing, pushing, staging changes. creating py files and functions, classes, etc although it's still under development it's ready and can help a lot..

# HOW TO USE
## INSTALLING THE TOOL:
run the [install.sh](https://github.com/Tigo-cmd/CLI_Source_Control/blob/main/install.sh) file as root eg,` sudo ./install.sh` and sit tight till it installs

![instal1](https://github.com/Tigo-cmd/CLI_Source_Control/assets/83285560/f8aa2376-3216-440b-8b40-34b2a1932c56)
![install2](https://github.com/Tigo-cmd/CLI_Source_Control/assets/83285560/905d38ff-b88d-472e-9f22-fa47d801a7ac)


# USING THE TOOL
run `sc -h` for help message on how to use the tool
stage files, commit, and push to git (utilizing the "git add, commit, push" )
 example:
run `sc -a 'filename' -c -p`

![helpdemo](https://github.com/Tigo-cmd/CLI_Source_Control/assets/83285560/ec2a8bcf-5c17-4464-9ce8-6b0166d29e2c)


it asks for commit messages and pushes automatically

![source_demo](https://github.com/Tigo-cmd/CLI_Source_Control/assets/83285560/ceeea791-f638-4e22-a4f5-339e92460682)


you can still run ` sc -p` to push after` sc -a 'filename' -c`

**Note** that `sc -a `and `-c `must be executed together otherwise it won't commit but exist successfully
** Note** **sc** will check if the current dir is a git repository before performing the operations if not the operations won't be successful


# CREATE SOURCE CODE FILES:
**sc** creates files based on their extensions if no extension is present it creates an empty text file and creates test files from the prefix and extensions
if the file exists it asks for permission to overwrite or not
example
use -t for normal source files, -t+ for functions , -t++ for classes more will be added in sc 2.0

`sc -t file.py`

![t](https://github.com/Tigo-cmd/CLI_Source_Control/assets/83285560/b2975ce6-8c30-40e7-9be3-80a02a44892f)


`sc -t+ file2.py`


asks for a prototype; if none, it is created without one and the user has to input the prototype manually

`sc -t++ file3.py`

![ttt](https://github.com/Tigo-cmd/CLI_Source_Control/assets/83285560/a279bf0b-66f1-4940-a7d0-9e39518975ff)



creates class files

# CREATE PACKAGES
it creates Python packages with an init file inside the directory more functionalities will be added later on in sc 2.0

`sc -d "python package name"`


![pkg](https://github.com/Tigo-cmd/CLI_Source_Control/assets/83285560/3da3a124-6f1c-4345-a6ec-5d59e30c7041)



# Try it
`sc -t file.py -t+ test_file.py -a file.py test_file.py -c -p`

** Note**: SC supports c file creations the same processes used above are also applicable to it


# MORE UP-AND-COMING FEATURES
**create a c file with auto adding of prototype to header files
**Auto-create test files based on functions and auto-test... ETC stay tuned and Happy Coding!!