Description:

This Job will create the script file which will retrieve the branch list from git 
and will copy it to the jenkins Home folder and make it executable. 
From there, crontab will run the script every minute

Jenkins Job:

    #!/bin/bash
    if [ -f RetriveBranchList.sh ]; then rm -f RetriveBranchList.sh; fi
    if [ -f ${Branches_File_Name} ]; then rm -f ${Branches_File_Name}; fi
    
    #Create the script file which will retrieve the branch list from git
    cat <<EOT > RetriveBranchList.sh
    #!/bin/bash
    git fetch
    git remote prune origin
    git branch -r | sed 's/origin\//,/' | head -c -1 > ${Branches_File_Name}
    sed -i -e '1s/^/branches=/' ${Branches_File_Name}
    sed -i -e '1s/,//' ${Branches_File_Name}
    tr -d '\n' < ${Branches_File_Name} > tmp.txt
    mv tmp.txt ${Branches_File_Name}
    cat ${Branches_File_Name} | tr -d " \t\n\r" > tmp.txt
    mv tmp.txt ${Branches_File_Name}
    
    #Copy the script to the jenkins Home folder and make it executable.
    #Crontab will run the script every minute
    EOT

    chmod +x RetriveBranchList.sh


./RetriveBranchList.sh






on file system:

ecrontab -e
* * * * * cd /var/lib/jenkins/workspace/branch-list/ && ./RetriveBranchList.sh