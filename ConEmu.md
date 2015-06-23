__GitBash sucks__ and gives too much trouble with basic tasks like copy pasting and saving the command line history. __[ConEmu](http://sourceforge.net/projects/conemu/)__ is an alternative Windows console that can be configured to use git as well as DOS and Unix-like commands. 

Here are the __instructions to configure__ it and forget about GitBash (don't uninstall it, though! ConEmu will use it under the scenes, so it's still needed...). 

1. __Download__ ConEmu from [here](http://www.fosshub.com/ConEmu.html) (Installer version).

1. __Install__ with default options.

1. Open it and play with it inserting a few commands, copy pasting stuff, etc. 
 * You can use it as your __default command line tool__ if you like by right clicking on its title, then in the menu choose _Settings_ -> _Integration_ -> _Default terms_. Tick the _Force ConEmu as default_ checkbox and save settings.

1. __Configure ConEmu to use GitBash__: 
 * Right click on ConEmu title -> _Settings_ -> _Startup_ -> _Tasks_ -> _+_ button
 * Add a title of your choice instead of the default _GroupXX_ title. 
 * If you plan to use ConEmu only for GitBash, you can tick the _Default task for new console_ checkbox. Otherwise configure HotKey.
 * Insert this in the _Task parameters_ (replace my home folder path with yours) :
 ```/single /Dir "C:\Users\raquel" /icon "%ProgramFiles(x86)%\Git\etc\git.ico"```
 * Insert this in the _Commands_ text area:
 ```%systemroot%\SysWOW64\cmd.exe /c ""%ProgramFiles(x86)%\Git\bin\sh.exe" --login -i" "-cur_console:t:Git Bash"```
 * Click _Save settings_ button.

1. __Restart ConEmu__. It should open with the GitBash shell if you choose to default to that in the previous step, or otherwise use the HotKey you've configured. You should be able to insert git commands now (e.g. ```git help```). Check also history is being kept.
