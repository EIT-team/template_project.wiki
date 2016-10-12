###How to configure GitBash on a Windows machine

1. __Download__ Git Bash from [here](https://msysgit.github.io).

1. __Install__ Git Bash:
 * Choose "Use Git from the Windows Command Prompt".
 * Choose "Checkout Windows Style".
 * Choose "MinTTY"

1. __Open__ Git Bash.

1. Let's __create a new repo__ to test git works and do some further configuration:
 * Create and initialise new repo in a new folder:
 
 ```
 mkdir -p ~/workspace/gitbashtest
 cd ~/workspace/gitbashtest
 git init
 ```
 
 * __Configure__ your user name and email so that git knows who you are. Also configure your preferred editor (let's assume it's Notepad++) as default git editor for commits/merge/revert/etc. 
 
 ```
 git config --global user.name "Raquel Alegre"
 git config --global user.email "r.alegre@ucl.ac.uk" #It doesn't need to be your GitHub email
 git config --global core.editor "'C:/Program Files (x86)/Notepad++/notepad++.exe ' -multiInst -notabba -nosession -noPlugin"
 git config --global push.default simple
 ```
 If you are going to use version control on MatLab, configure this too:
 ```
 git config --global core.autocrlf false
 ```
 
 * Let's __commit__ a file to the repo and check all is good.

 ```
 echo "Testing Git Bash..." > test.txt
 git add .
 git status
 git commit #Should prompt you with Notepad++ to insert new commit message.
 git log #Should show your author and email as you configured them in previous step
 ```

 * Go to [GitHub](https://github.com) and __create a new repository__ (top right + button, then _New repository_). Name it planets, add short description, make it public and don't choose the README option. Click _Create Repository_.
 
 * Copy and paste in your terminal the given commands for the option "…or push an existing repository from the command line". __Make sure you have chosen the SSH option (not HTTPS)__ so that your repo starts with ```git@github```. This will be important later on when we configure your SSH Keys. The clue is on the name ;)
So you should be executing in your terminal something like this:
 ```
git remote add origin git@github.com:raquel-ucl/planets.git
git push -u origin master
 ```
 Note ```git push``` won't work until the SSH keys are configured (following section). If it's a public repository, you can use the HTTPS remote instead and choose not to configure your SSH keys.

1. Let's configure new __SSH keys__ so that you are not prompted for user/pass details every time you push.
 * Confirm the file ```~/.ssh/id_rsa.pub``` doesn't exist already.
 * Follow some customised instructions inspired by [this GitHub site](https://help.github.com/articles/generating-ssh-keys/).
 ```
 ssh-keygen -t rsa -b 4096 -C "r.alegre@ucl.ac.uk"
  #Press ENTER when prompted for file to save the key 
  #Insert any passphrase you like
 eval "$(ssh-agent -s)"
 ssh-add ~/.ssh/id_rsa
 notepad ~/.ssh/id_rsa.pub
 ```
#copy and paste the key from notepad

  * At this point, you should have your __SSH keys saved in your clipboard__.

1. __Log in [GitHub](https://github.com)__ and follow the following steps:
 * On the top right corner, click on your avatar and select _Settings_.
 * On the left menu, choose _SSH Keys_. 
 * Click on the _Add SSH Key_ button, give it a name (e.g. EIT Win7 PC) and paste the key (contents on your clipboard) and click the _Add key_ button.

1. Go back to __Git Bash__ to __test__ this has worked:
 * Check ``` ssh -T git@github.com ``` returns ```Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.```
 * Try to __push now__ with ```git push```, it shouldn't ask for user/password details anymore, as long as you are using the SSH remote URL (i.e. the one starting with git@github). It might ask to add the RSA host key to the list of known hosts, but only the first time. Reply yes.
 * NOTE: To make sure your repository remote is properly configured with SSH access, you can check with:
  ```git remote -v```
 If it lists a remote that starts with "https://", then you need to change that to use the SSH url, for example:
 ```git remote set-url origin  git@github.com:EIT-team/ScouseTom.git ```
 Check again with ```git remote -v``` to make sure the origin's URL has been set up properly.

1. __Clean up__:
 * Remove test repo: ```rm -rf ~/workspace/gitbashtest```
 * Remove repo from GitHub: go to the repository you have just created -> Settings -> Danger Zone -> Delete this repository. Follow instructions to delete it.

1. Optionally, install a version control GUI tool like SourceTree. Get it [here](https://www.sourcetreeapp.com/download/). It should automatically use your SSH keys with no extra configuration.








 