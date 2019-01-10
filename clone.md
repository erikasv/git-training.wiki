# git clone

`git clone <repository_url>`

GitHub offers 2 options for the `<repository_url>`, in the case of this project they are:

* HTTPS: `https://github.com/erikasv/git-training.git`
* SSH: `git@github.com:erikasv/git-training.git`

I think choosing between them is a matter of preference, SSH requires extra config, but it's more secure, and HTTPS is just easier to go.

To set up your account to use SSH follow these instructions: https://help.github.com/articles/connecting-to-github-with-ssh/. Also, you can change the HTTPS URL to: `https://<your_username>@github.com/erikasv/git-training.git` to avoid writing your username in future cases.

To learn more about accepted URL syntaxes on git go to: https://git-scm.com/docs/git-clone#URLS.

This command will create a folder with the repository name and the version of [HEAD](TODO_link_to_HEAD_page) on the remote (usually master).

Example: `git clone https://github.com/erikasv/git-training.git`

## Options

* `-b` or `--branch` to choose the branch to point the local [HEAD](TODO_link_to_HEAD_page)

  **Example**: The default branch on this repo is *master*, to clone in develop: `git clone -b develop https://github.com/erikasv/git-training.git`

* `<directory_name>` to clone the repo into the desired directory. If the directory already exists, it must be empty.

  **Example**: This will clone the repo in the *play-with-git* directory: `git clone https://github.com/erikasv/git-training.git play-with-git`
