If you hate using GUI for programming (clumsy...), you can use linux to ssh into Windows Powershell to run the build:
* on the build machine of Windows Server, as Administrator, run this to install openssh server:
* choco shall be installed by prev setup
```
choco install openssh -params ‘”/SSHServerFeature /KeyBasedAuthenticationFeature”‘


// you can specify powershell as def shell by such powershell regedit cmd if you like:
New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```
* also you can install other tools like vim, etc., thru choco
* then from linux, you can ssh into it.
* now switch to runas admin and  prepare the msbuild (this is the example for how to do that in powershell ps1 script for VS2019):
```
pushd "C:\Program Files (x86)\Microsoft Visual Studio\2019\Professional\Common7\Tools"
cmd /c "VsDevCmd.bat&set" |
foreach {
  if ($_ -match "=") {
    $v = $_.split("="); set-item -force -path "ENV:\$($v[0])"  -value "$($v[1])"
  }
}
popd


set-item -force -path "ENV:GOROOT" -value "C:\Go"
set-item -force -path "ENV:GOPATH" -value "C:\den\depot2\Cloud\Agent"

set-item -force -path "ENV:Path" -value (".;" + $Env:GOROOT + "\bin;" + $Env:GOPATH + "\bin;" + $Env:Path)
set-item -force -path "ENV:Path" -value ($Env:Path + ";C:\Program Files\Java\jdk-13.0.2\bin;")

Set-PSReadLineOption -EditMode Emacs
pushd "C:\proj/path/"
Write-Host "`nVisual Studio 2019 Command Prompt variables set." -ForegroundColor Yellow

function global:prompt {  # Multiple Write-Host commands with color
    Write-Host("admin@") -nonewline
    Write-Host(hostname) -nonewline -foregroundcolor DarkYellow
    Write-Host(":") -nonewline
    Write-Host(pwd) -nonewline
    return "$ "
}
```
* now you can run msbuild, vim, p4 as you want in cmdline only!