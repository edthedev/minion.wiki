# Installation as an Antigen Plugin
Minion can be installed as an [Antigen](https://github.com/zsh-users/antigen) plugin.

*You can safely run Minion as both an Antigen plugin and a [Vim plugin](Install_Vim_Plugin) at the same time. Both installations will simply use the ~/.minion file for configuration.*

Requirements:
 - [Python 2.6 or 2.7](https://www.python.org/downloads/)
 - [Zsh](http://www.zsh.org/)
 - [Antigen](https://github.com/zsh-users/antigen)

1. [Install Antigen](https://github.com/zsh-users/antigen#usage)

2.  Add the following line to your .zshrc:

	antigen bundle edthedev/minion

Be sure to add if after the Antigen source command and before the Antigen apply command:

	# Too soon.
	source /path-to-antigen-clone/antigen.zsh
	...
	# Anywhere in here is fine...
	antigen bundle edthedev/minion
	...
	antigen apply
	# Too late.

3. Start a new instance of Zshell.
Minion will be cloned into ~/.antigen/repos, and the default ~/.minion will be created if it did not already exist. All minion commands should now appear on your Zshell path.

4. (Optional) Edit the alias file to enable or disable your preferred minion aliases. Restart Zshell when finished.

	~/.antigen/repos/https-COLON--SLASH--SLASH-github.com-SLASH-edthedev-SLASH-minion.git/aliases_for_minion.zsh

5. (Optional) Edit `~/.minion` to set your notes directory.

	```
	[notes]
	home = ~/Documents
	```

6. (Optional) Edit `~/.minion` to modify the default editor, templates, and text file extension.

	```
	[compose]
	templates = /Users/edward/.vim/bundle/minion/plugin/../templates
	extension = .md
	editor = vim
	```
