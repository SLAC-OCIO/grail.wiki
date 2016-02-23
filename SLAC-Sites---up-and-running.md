## Getting started with Development on SLAC Websites

### Loading Code as a Project
Open your preferred IDE (PHPStorm, Sublime Text or Atom)

**If using PHPStorm**, chose 'Open' once you load PHPStorm

If you're working on a SLAC site installed via this script, and you used default settings, your sites are located in `/var/sites/sitename`

Use PHPStorm finder utility to descend directories to `/var/www/slac-features`

Select 'Ok' This will load the project into the PHPStorm window. At this point, you're ready to start coding.

Your website should be reachable by loading a browser and entering `http://slac-features/` into the address field. Remember the trailing slash.

**If using Sublime Text** chose File > Open and browse to your directory `/var/sites/slac-features`

Ensuring you have the directory selected, click 'Open'

Reaching your website is the same for PHPstorm

### Adding a new site for local development

Begin by cloning the repository that contains the repository you're working with. We'll be working with the [SLAC Features](https://github.com/SLAC-OCIO/slac-features.git) codebase

Cloning to the `/var/sites/` directory is recommended.

Included in the Grail package is a script, named *virtualhost.sh* it is located in your bin directory `/Users/yourusername/bin`

Open a terminal (Command + Space, type 'terminal' hit enter)

You'll enter the path to the script and give it parameters.

For example, were I to setup my local machine to load a site called 'slac-ext', in the terminal I would enter:

`~/bin/virtualhost.sh slac-ext`

You will receive output that resembles the following:

```
Enter your password to continue...
Password:
Create http://slac-ext:80/? [Y/n]: y
Creating a virtualhost for slac-ext...
+ Adding slac-ext to /etc/hosts... done
+ Looking in /var/sites for an existing document root to use...
  searching to a maximum directory depth of 2. This could take some time...
  - Use /var/sites/slac-ext as the virtualhost folder? [Y/n] /var/sites/slac-ext
  + Creating folder /var/sites/slac-ext... done
+ Creating 'index.html'... done
+ Creating virtualhost file... done
+ Flushing cache... done
+ Restarting Apache... done

http://slac-ext:80/ is set up and ready for use.
```

