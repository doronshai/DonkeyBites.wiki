[PS1 Generator](http://bashrcgenerator.com/)


### PS1 with git branch (only when interactive shell is used):
`if [[ $- == *i* ]]
then
   export PS1="\[\033[38;5;6m\][\[$(tput sgr0)\]\[\033[38;5;14m\]\w\[$(tput sgr0)\]\[\033[38;5;6m\]]\[$(tput sgr0)\]\[\033[38;5;15m\] (\$(git branch 2>/dev/null | grep '^*' | colrm 1 2))\n\[$(tput sgr0)\]\[\033[38;5;11m\]\u\[$(tput sgr0)\]\[\033[38;5;15m\]@\h: \[$(tput sgr0)\]"
fi`



### git Auto-Completion
(taken also from http://code-worrier.com/blog/autocomplete-git/)
`curl https://raw.githubusercontent.com/git/git/master/contrib/completion/git-completion.bash -o ~/.git-completion.bash`

source ~/.git-completion.bash