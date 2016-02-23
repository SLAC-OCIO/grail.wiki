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

Included in the Grail package is a script, named *virtualhost.sh* it is located in your bin directory `/Users/yourusername/bin`

Open a terminal (Command + Space, type 'terminal' hit enter)

You'll enter the path to the script and give it parameters.

For example, were I to setup my local machine to load a site called 'slac-ext', in the terminal I would enter:

`~/bin/virtualhost.sh slac-ext`

```
