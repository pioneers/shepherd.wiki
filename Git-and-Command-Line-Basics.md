# Git and Command Line Basics

Everything you need to get started on the terminal!

## Quick Reference
| Command | Description |
| :---:   | :-----      |
|  `git status` | See cool git information like current branch, staged files, etc. |
| `git add [filename]` | Adds a file to be committed. `[filename]` can be a file/folder name, `*` for all files, or `.` for current folder. |
| `git commit -m "[message]"` | Save all added files to a commit, and give the commit a helpful message. |
| `git pull` | Download and merge in changes from the remote (Github) repo. |
| `git push` | Upload changes to the remote (Github) repo. |
| `ls`  | List files in the current directory. |
| `cd [foldername]` | Go to `[foldername]`; this can be a sub-folder in the current folder, or `..` to go "back" to a parent folder. |

## Extended Quick Reference
| Command | Description |
| :---:   | :-----      |
| `python3 [filename.py]` | Runs the python file `[filename.py]`. Depending on your computer, the commands might be `python` or `py` instead of `python3`. |
| `touch [filename]` | Create a file with the name `[filename]` |
| `mkdir [foldername]` | Create a folder with the name `[foldername]` |
| `cat [filename]` | Print out all the contents of `[filename]` |
| `pwd` | Tells you where you are; the name stands for "print working directory" |
| `rm [filename]`  | Deletes a file. Be careful when using this! |
| `cp [oldfilename] [newfilename]` | Copy a file from `[oldfilename]` to `[newfilename]`. For example, `cp folder1/cheese.txt folder2/cheese.txt` copies `cheese.txt` from `folder1` into `folder2`.|
| `mv [oldfilename] [newfilename]` | Move or rename a file. Usage is the same as `cp` |
| `git clone [repourl]` | Copies a remote (Github) repository from the given url, into a new git repo on your computer. |
| `git init` | Turn the current folder into a new git repo. This repo will have no remotes, unless you add them. |
| `git remote -v` | Lists the repo's remotes. Useful for debugging. |

## Exiting Vim

Sometimes if you forget the `-m "[message]"` when running `git commit`, or when running `git pull`, your terminal might suddenly throw you into a strange and unfamiliar environment that looks roughly like this:

![a screenshot of vim](vim.png)

This is an ancient text editor called `vim`/Vim. Vim was made specifically to trap unwary young students in a never-ending nightmare that thwarts the best attempts at escape. However, there's a secret passcode passed down by ancient wizards, that will let you sneak out unharmed (usually):
1. First, press `Esc`. This will ensure you're in Vim's "normal" mode, instead of "insert" mode.
2. Then type `:x`. You will need to hold `shift` to type the colon. If successful, you should see `:x` near the bottom-left of the screen. If not, press `Esc` twice, then try again. In vim, `:x` means "save and quit".
3. Press `Enter`. This should close vim, giving you back your normal terminal. Congratulations!

Why does Git do this? Although `vim` is primarily a trap, it can also be a powerful text editor. If you're curious, and would like to join the dark side, you can learn `vim` by running the command `vimtutor`, or by trying one of these intros: [ocf](https://decal.ocf.berkeley.edu/labs/b2/#a-quick-intro-to-vim), [openvim](https://www.openvim.com/).

## Basic Git Workflow (TODO)

This is a tutorial on git status, add, commit, pull, push

## Merge Conflicts and How to Panic Appropriately (TODO)

This is a tutorial on what do do if you see a merge conflict

## Terminal Fun Facts (TODO)

You can press `Tab` to autocomplete, or `Ctrl-R` to try to autocomplete from your history as you're typing. 

Tmux might be useful.

## Advanced Git Workflow (TODO)

this is a tutorial on branches and checkout and maybe more stuff

## How Git Works under the hood (TODO - kinda optional)

This will just be a link to gitlet
