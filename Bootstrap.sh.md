To utilize the package open a terminal app:

Click Finder -> in the Location bar at the top of your screen, click go -> click Applications -> Utilities -> Terminal

You can also use Command+space (+space) -> type terminal -> type Enter

Copy the line below (command+c) and paste it (command+v) into the terminal window and type enter

`curl https://raw.githubusercontent.com/SLAC-Lab/mac-dev-deployment/master/bootstrap.sh | bash`

Caveats; There seems to be some timeouts with Homebrew and random packages. I can't really control those. Should you experience timeouts, or failures due to timeouts please re-run the above command.

You will know you are finished with you see the words:

`All Done! Happy Coding!`

You may see warnings and errors, they are generally safe to ignore. As with all software, please examine the source before running a command a guy in a lab tells you to.


## Next steps
If you're not doing Drupal development for SLAC, the next steps won't interest you.
If you're accomplished with git and Github, cloning our Drupal repositories is no different than any other project.

If you are developing Drupal, you can save a lot of time and possible RSI by installing [ssh keys](https://github.com/SLAC-Lab/mac-dev-deployment/wiki/SSH-and-Keys). 

Should you need help grabbing the code, a script has been written to initially obtain the codebases.
Please see [slac_sites](https://github.com/SLAC-Lab/mac-dev-deployment/blob/master/slac-sites.py) script.

Using it is simple, follow the directions [here](https://github.com/SLAC-Lab/mac-dev-deployment/wiki/SLAC-Sites-script)