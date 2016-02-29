Install the dynamic choice parameter and then set a job to use this plugin for parameters

``def gitURL = "git@GIT:Team/REPO.git"``
``def command = "git ls-remote -h $gitURL"``

``def proc = command.execute()``
``proc.waitFor()              ``

``if ( proc.exitValue() != 0 ) {``
   ``println "Error, ${proc.err.text}"``
   ``System.exit(-1)``
``}``

``def branches = proc.in.text.readLines().collect { ``
    ``it.replaceAll(/[a-z0-9]*\trefs\/heads\//, '') ``
``}``