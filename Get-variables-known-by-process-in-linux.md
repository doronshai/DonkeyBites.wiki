    #!/bin/bash
    pid=$(ps -ef | grep TEXT | grep SurvivorRatio | awk '{print }')
    cat /proc/$pid/environ | tr '\0' '\n'