# 🚧 Contributing
When contributing to this project first make sure that the issue or feature you are trying to resolve has been defined in an issue and has been added to the [Roadmap](https://github.com/stephend017/discord_ritoman/projects/1) and specifically is under the `planned` tab (projects that have been approved but not started). Once the project is started you can move it to the `current` tab under the roadmap. During this time you should actively develop and test your feature / issue. Once completed you should open a PR and wait for it to be approved and merged or for feedback on how to rework or fix any issues.

# 🌎 Environment
This project contains several different dev-ops tools to help make the development process easier. The only development requirements are a Linux based machine or VM (this includes wsl 1 & 2), which has python3.8+ and docker installed. 
- [Installing 🐍 python3.8 on ubuntu](https://linuxize.com/post/how-to-install-python-3-8-on-ubuntu-18-04/)
- [Installing 🐋 docker on ubuntu](https://docs.docker.com/engine/install/ubuntu/)

# 🛠️ Project Setup
Once you have installed the prerequisites (see above), to setup the project environment you need to follow these steps. Most of the complex steps have been automated away and these steps for now will not be automated any further.

## Repository Management
This section will go over all the different repository management features you may encounter when dealing with this project. For information on how to setup the repo for the first time [this article](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo) by Github is a fantastic source on how to do so properly. It goes over forking, cloning and remote branches. 

## Project Setup
In the `scripts/` folder of the project there are 3 different bash scripts `setup_env.sh`, `run_tests.sh` and `cleanup_env.sh`. They are pretty self explanatory in what they do but for project setup you will have to run the `setup_env.sh` script. This will create a virtual environment for you to work off of, install all python dependencies, setup testing (tox) and setup a postgres database in a docker container for testing. 

```bash
# in terminal in project folder
# command to give execute permissions to this script
chmod +x ./scripts/setup_env.sh

# command to run script
./scripts/setup_env.sh
``` 

Once you have run `setup_env.sh` the final step you need to do before beginning development is to activate the virtual environment created by it. Being inside this environment is required to commit files to your active branch because this project uses [pre-commit](https://pre-commit.com/) to ensure commit quality (pre-commit is installed as a virtual environment dev dependency).

```bash
# in terminal in project folder
# command to open virtual environment
source ./env/bin/activate 

# NOTE: this cannot be automated away reasons I cannot explain clearly
```
