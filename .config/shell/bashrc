#
# ~/.bashrc
#

# If not running interactively, don't do anything
[[ $- != *i* ]] && return

alias ls='ls --color=auto'
alias grep='grep --color=auto'

# Git prompt setup
if [ -f /usr/share/git/completion/git-prompt.sh ]; then
    source /usr/share/git/completion/git-prompt.sh
fi

# Fancy prompt with git branch
PS1='\[\e[1;32m\]➜ \[\e[0;36m\]\u \[\e[0;35m\]\w \[\e[0;33m\]$(__git_ps1 " %s")\[\e[0m\] \$ '


alias dotfiles='/usr/bin/git --git-dir=/home/subaina/.dotfiles/ --work-tree=/home/subaina'
alias dotfiles='/usr/bin/git --git-dir=/home/subaina/.dotfiles/ --work-tree=/home/subaina'
