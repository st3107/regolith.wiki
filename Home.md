# Regolith wiki

Welcome to the regolith wiki!

## Installation (for Billinge group members)

Install [anaconda3](https://www.anaconda.com/distribution/) on the computer.

Open the terminal and type in following command to create an environment called regoltih.

``conda create -n regolith python=3.6``

Activate the environment.

``conda activate regolith``

Install the regolith and its dependency from the conda-forge.

``conda install -c conda-forge regolith``

Remove the regolith package in the environment.

``conda remove --force regolith``

Fork the regolith repo ([link here](https://github.com/regro/regolith)). [Here](https://help.github.com/en/github/getting-started-with-github/fork-a-repo) is the help on how to fork repo if you  are new to the git.

Clone the forked repo from the url. [Here](https://help.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository) is the help on how to clone a repo.
Basically, it will be a command like below. ``<your user name>`` is the name of your github.

``git clone git@github.com:<your user name>/regolith.git``

Go into the local regolith reop.

``cd regolith``

Install the regolith in development mode.

``pip install -e .``

Now, the installation is finished. Test it.

``regolith --help``

If there is no error, the regolith has been successfully installed.

Finally, add the upstream to your repo so that you can get the update.

``git remote add upstream git@github.com:regro/regolith.git``

## Add Simon's remote (for Billinge group member)

If you would like to use some of the features developed on Simon's branches, you need to add Simon's repo as one of the remotes. Use the following command.

``git remote add sbillinge git@github.com:sbillinge/regolith.git``

For example, you would like to use the ``sm_grp_mtgs_html`` branch, checkout a local branch tracking that.

``git checkout -b sm_grp_mtgs_html -t sbillinge/sm_grp_mtgs_html``

## Trouble shooting

### Need to type in user name and pass word every time

If you are asked for user name and password every time, check if you are connect to yor remote using https by the following command.

``git remote -v``

If you see `htttps` appeared in the output, it is recommended to change the remote url to ssh connection.
[Here](https://help.github.com/en/github/using-git/changing-a-remotes-url) is the help on how to change the remote url.

After you change the remote connection to ssh, check if you add the ssh key for your github account.
[Here](https://help.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh) is the help on how to generate and add the key.

### Cannot find module

For some branches in development, they require some modules not included in the conda recipe.
If you encounter bugs about `module not found`, install it using conda.

For example, there is module called `nameparser` missing. Then, you need to search 'anaconda nameparser' online.
Find the webpage and it will tell you how to install it.
An example is the anaconda webpage of [nameparser](https://anaconda.org/conda-forge/nameparser)

Before you install the package, make sure you are in the `regolith` environment. If not, activate it.

``conda activate regolith``
