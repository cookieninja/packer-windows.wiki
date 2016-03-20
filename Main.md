Welcome to the packer-windows wiki!

The purpose of this fork is do the following:
1. Update packer configuration to use locally stored Windows ISO images instead of downloading them anew for every build.
2. Amend supporting scripts so that they use local files instead of downloading supporting resources anew for every build.
3. Create a script that will fetch all of these remote resources, because it's a bad idea to store them in this git repository.

The motivation for making these adjustments is that I am sometimes working on automated builds in locations where I either have no internet connection or a very slow one, so I cannot use them if I have to download gigabytes of resources repeatedly.#

A fork seems to be the only way because I don't have time to find a way to integrate them into the original repository, though it is something I would like to look into another time.