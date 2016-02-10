To utilize the package open a terminal app:

Click Finder -> in the Location bar at the top of your screen, click go -> click Applications -> Utilities -> Terminal

You can also use Command+space (+space) -> type terminal -> type Enter

Copy the line below (command+c) and paste it (command+v) into the terminal window and type enter

`curl https://raw.githubusercontent.com/SLAC-Lab/mac-dev-deployment/master/bootstrap.sh | bash`

Caveats; There seems to be some timeouts with Homebrew and random packages. I can't really control those. Should you experience timeouts, or failures due to timeouts please re-run the above command.

You will know you are finished with you see the words:

`All Done! Happy Coding!`

You may see warnings and errors, they are generally safe to ignore. As with all software, please examine the source before running a command a guy in a lab tells you to.