## Projects with an existing Git history

If your project already uses Git, you can merge its history with the `roflmao` history:

    git remote add roflmao git@github.com:lolengine/lol-roflmao.git
    git fetch roflmao
    git merge --allow-unrelated-histories roflmao/master -m 'Merge roflmao project history'
    git submodule update --init --recursive