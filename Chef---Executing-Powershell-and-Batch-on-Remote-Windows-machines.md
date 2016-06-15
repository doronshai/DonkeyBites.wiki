When trying to run powershell / batch resources in a chef recepie, you might get the following exceptions:

`Mixlib::ShellOut::ShellCommandFailed: Expected process to exit with [0], but received '-2147023895'`

`STDERR: Process is terminated due to StackOverflowException.`

According to [this article](http://stackoverflow.com/questions/19816109/enter-pssession-causes-a-stack-overflow-exception) WinRM remote sessions have a default memory limit of 150MB. 

This can be fixed on the remote machoine (Chef Node) using [this guide](https://msdn.microsoft.com/en-us/library/ee309367(v=vs.85).aspx)