When working in Jenkins:

    $TRIMMED_WORKSPACE = "$env:WORKSPACE.Substring(3,$env:WORKSPACE.length-3)"

    $TRIMMED_WORKSPACE = [string]::Format("{0}",$env:WORKSPACE.Replace(":","$"))

    [string]::Format("C:\Deployment\{0}\{1}",$env:JOB_NAME,$ENV:BUILD_ID) | Write-host