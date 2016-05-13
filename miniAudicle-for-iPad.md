# miniAudicle for iPad

## Getting out the source code

First clone the miniAudicle repo. 

    git clone https://github.com/ccrma/miniAudicle.git

Then switch to the `ipad` branch.

    cd miniAudicle
    git checkout ipad

Initialize submodules:

    git submodule init

Update submodules:

    git submodule update

Note: Submodules can be tricky. You should generally update submodules every time you switch branches or pull new changes to ensure you are on the latest version of a given submodule. 