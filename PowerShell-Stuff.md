**Remove Element from XML File wuing PowerShell**

    #Set file path
    $File = 'C:\Jenkins\workspace\DS_Build_Component\ThisFile.xml'

    #Get file contents as XML
    [xml]$xml = Get-Content $File

    #Remove the content of the 5th property Group
    $Remove = $xml.Project.PropertyGroup[4].RemoveAll()

    #Save file
    $xml.Save($File)