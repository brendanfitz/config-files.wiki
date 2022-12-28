I keep having an issue where I can't copy/paste from Vim in Alacritty.

Per [this post](https://superuser.com/questions/436890/cant-copy-to-clipboard-from-vim), the solve seems
to be running `:set mouse=v`.

I added this to the last line of my vimrc but it still isn't working.

I'm wondering if it's the way arch is sourcing my vimrc. Right now my vimrc is located in `/etc/vimrc`. Maybe I need to add it to another vimrc?