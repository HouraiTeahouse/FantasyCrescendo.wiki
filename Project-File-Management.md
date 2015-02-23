This project, due to the files involved, is split into two file storage locations:

* This git repo - this is for code and text only! This makes it easier for git to handle the source easier.
 * Unity files created with the project open are OK. We set the project to use text serialization, so source controlling them with the Git repo is OK.
* Dropbox - Anything required for the project to work that isn't code or text. This includes music, sound effects, sprites, textures, models, etc, and their associated project .meta files.

There is a reasoning for this: Git does not do a good job of tracking changes in binary files. It saves a compressed version of the binary with each change that is made, no matter how small. With certain files like models, this means each change is another copy of that model is added to the repo with each committed change. This quickly bogs down the git repo as a whole and due to Github's 1GB suggested warning, we need to avoid that at all costs.

#Setting up the Project

As usual, clone the repository. This will pull only the code and the Unity generated assets. To get the rest of the Assets run the following commands in the command line, while in the repository:

    git submodule init
    git submodule update

If you are using a GUI based git client, then you might need to look into either using git from the command line, or find a way to deal with submodules in your git client.

#Keeping up to date with the Project

If changes were made to the Assets repostitory, you will need to push those changes BEFORE you commit to the main repository. Typical command structure looks like this:

    git submodule foreach git add --all
    git submodule foreach git commit
    git submodule foreach git push
    git add --all
    git commit
    git push