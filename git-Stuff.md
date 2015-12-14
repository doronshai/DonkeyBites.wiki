## git hooks

http://blog.hgomez.net/2015/03/02/Gitlab-custom-hooks-Bash-Way.html



## Delete multiple branches

git branch -r | awk -F/ '/\/S_T_R_I_N_G/{print $2}' | xargs -I {} git push origin :{}