Use extended Choice parameter:
- use "Choose Source for Value" and fill the Property File & Property Key
- Choose defualt value

In the system that run this script (mostly Jenkins master) git clone the repo to somewhere... put the script below in it's root

`#!/usr/bin/env bash`

`prefix="origin\/"`
`FaltList=""`
`line=1`
`rawList=$(git branch -r)`

`rawList=$(echo "$rawList" | sed "1 d")`

`for p in $rawList`
`do`
    `if [ "${line}" = "1" ]; then`
        `FaltList="Branches=${p#$prefix}"`
        `else`
        `FaltList="$FaltList,${p#$prefix}"`
        `fi`
        `line=line+1;`
`done`

`echo "${FaltList}" > /var/lib/gitForBranchList/branchList.txt`
