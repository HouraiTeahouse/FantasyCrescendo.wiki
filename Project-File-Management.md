This project, due to the files involved, is split into two file storage locations:

* This git repo - this is for code and text only! This makes it easier for git to handle the source easier.
 * Unity files created with the project open are OK. We set the project to use text serialization, so source controlling them with the Git repo is OK.
* Dropbox - Anything required for the project to work that isn't code or text. This includes music, sound effects, sprites, textures, models, etc, and their associated project .meta files.

There is a reasoning for this: Git does not do a good job of tracking changes in binary files. It saves a compressed version of the binary with each change that is made, no matter how small. With certain files like models, this means each change is another copy of that model is added to the repo with each committed change. This quickly bogs down the git repo as a whole and due to Github's 1GB suggested warning, we need to avoid that at all costs.

#Setting up the Project

As usual, clone the repository. Then go to this [dropbox folder](https://www.dropbox.com/sh/hejryve4qeqcyz1/AABkeoibnJU45UeE5ScpFwoTa?dl=0), download it (as a zip or however you will), and copy the contents into the Assets folder.

#Keeping up to date with the Project

Each time you pull from the repository new code, copy any new files (or the entire folder) in.

When committing, please note if you updated the assets folder or not, and copy the Non-Git folder from Assets into the Dropbox folder.