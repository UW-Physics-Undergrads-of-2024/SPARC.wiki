This guide will explain how to set up git on your GitHub account and on your computer so that you can begin making contributions to the software.

Windows
-------

1. Open PowerShell in administrator mode and check if ssh-agent is enabled using the command `Get-Service ssh-agent | Select StartType`. Check the status return. If it says "disabled" as it does in the example below, you'll need to enable it.
`StartType
---------
Disabled`
To enable ssh-agent, type `Get-Service -Name ssh-agent | Set-Service -StartupType Manual` and hit ENTER.
2. Open Command Prompt in administrator mode and use the command `ssh-keygen -t ed25519 -C "your_email@example.com"`. This will return the message: `Enter a file in which to save the key (/c/Users/YOU/.ssh/id_ALGORITHM):`
3. Install [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) on your computer.
