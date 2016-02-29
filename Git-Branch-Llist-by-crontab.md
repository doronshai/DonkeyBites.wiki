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
