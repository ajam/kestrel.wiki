The full Snowy Owl setup requires three things:

1. A GitHub "team" designating members who have S3 publish privileges.
2. A server running Snowy Owl Server. This will mirror your watched projects and be your staging web server for them. It will also deploy your projects to S3.
3. The command-line interface installed on your local machine.


## 1. Creating a GitHub team for publishers

Go to your organization's "Teams" page, make a new team with your desired name and add your members. You'll need the team id. It's okay though because you'll be using the access token in `config.json` when configuring your server.

You can use the GitHub API to retrieve the list your organization's teams from the following url, replacing `:org` with your organization's name and `:access_token` with an administrator's access token who is also a member of the publishers team.

<https://api.github.com/orgs/:org/teams?access_token=:access_token>

To generate an access token, go to the [Applications panel](https://github.com/settings/applications) of your account settings. The permissions it needs are `repo`, `write:repo_hook` and `read:org`. Make note of this token since you'll need to enter it for `config.json` since it will be used to authenticate if users are on the publishers team when you run the server.

## 2. Setting up the server

Install the server on some other machine. Tested on Ubuntu 12.04.

### Installing nodejs, python, pip, git and other goodies

````
sudo apt-get update
sudo apt-get install -y python-software-properties python g++ make python-pip
sudo apt-get install tmux
sudo add-apt-repository ppa:chris-lea/node.js
sudo apt-get update
sudo apt-get install nodejs

sudo apt-get install mailutils # For crontab logs, say okay to all prompts
sudo apt-get install git-core
````

### Grab the package and install it

I like to install things in a folder called `tasks` .

````
mkdir tasks
cd tasks
git clone https://github.com/mhkeller/snowy-owl
cd snowy-owl && sudo npm install
````

### Install the AWS CLI for publishing to S3

````
sudo pip install awscli
````

### Configure it

Rename `config.sample.json` to `config.json` and [set your values](https://github.com/mhkeller/snowy-owl/#server-configuration). If you want to publish your files to S3, [set up your aws credentials](https://github.com/mhkeller/snowy-owl#aws-configuration).

### Set up the listening server as a service

Install the Forever module

````
npm install forever -g
````

This will set up the sever that listens for changes in GitHub to run all the time. The paths assume you've installed it on Ubuntu 12.04, your username is `ubuntu` and you've installed the server files in a folder called `tasks`

````
forever start /home/ubuntu/tasks/snowy-owl/src/server.js
````

Also make sure the server starts up on reboot by opening up your crontab with `crontab -e`

Add this line in your file. This assume Forever module was installed in `/usr/bin/`. To test on your machine, run `which forever`.

````
@reboot /usr/bin/forever start /home/ubuntu/tasks/snowy-owl/src/server.js
````

### Start the preview server

````
forever start /home/ubuntu/tasks/snowy-owl/node_modules/git-static-diffuse/examples/server.js --repositories /home/ubuntu/tasks/snowy-owl/repositories
````

And, like we did before, make sure it starts on reboot

````
@reboot /usr/bin/forever start /home/ubuntu/tasks/snowy-owl/node_modules/git-static-diffuse/examples/server.js --repositories /home/ubuntu/tasks/snowy-owl/repositories
````

Make sure the ports you've selected for each of these servers is open. The listener defaults to `9001` and the staging server port `3000`.

## 3. Installing the command-line interface

### Install the CLI on the machine you'll be editing and committing code from.

````
npm install snowy-owl-cli -g
````

### Configure it

Running `swoop config` will let you enter your settings. Each person installing the cli should have their own access token in order to initialize new projects. `swoop init` will create a new repository and set up the web hook for the Snowy Owl server to listen to commits. 

They can generate the access token by going into their GitHub account settings and clicking on [Applications](https://github.com/settings/applications) and then [Generate new token](https://github.com/settings/tokens/new). The token should have `public_repo` and `write:repo_hook`. If you are going to be using private repos, also check `repo`.

You can skip this step if you want to do this manually or you don't want someone to create repos and hooks. Normal committing and deploying will work without it.

````
swoop config
````

Next: Read [its instructions](http://github.com/mhkeller/snowy-owl-cli) for usage details.
