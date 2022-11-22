This guide will explain how to set up git on your GitHub account and on your computer so that you can begin making contributions to the software.

Windows
-------

1. Open PowerShell in administrator mode and check if ssh-agent is enabled using the command: 
`Get-Service ssh-agent | Select StartType` 
Check the status return. If it says "disabled" as it does in the example below, you'll need to enable it.

```StartType
---------
Disabled```

To enable ssh-agent, type `Get-Service -Name ssh-agent | Set-Service -StartupType Manual` and hit ENTER.
2. Install [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) on your computer.
3. Open Command Prompt in administrator mode and use the command 
`ssh-keygen -t ed25519 -C "your_email@example.com"` 
This will return the message: 
`Enter a file in which to save the key (/c/Users/YOU/.ssh/id_ALGORITHM):`
Either hit ENTER to use the given directory or enter the path to the directory where you want your ssh keys to be saved and then press ENTER. You will then be prompted with:
`Enter passphrase (empty for no passphrase): [Type a passphrase]
Enter same passphrase again: [Type passphrase again]`
Note that the text being typed will not appear as you type it. Just type it out from memory and confirm the password. This will then generate your ssh key.
4. Open file explorer and go to the directory where your ssh keys are saved and check if the keys are there. Enter the command `ssh-agent -s` followed by `ssh-add "Path_to_private_key"`. Note that your private key does not have the `.pub` file extension. Turn on file extensions using the `view` tab in file explorer if you are unsure. 
5. Enter the command: `git config --global gpg.format ssh` followed by `git config --global user.signingkey /PATH/TO/.SSH/KEY.PUB`
6. Optionally, you can then use the command `git config --global commit.gpgsign true` so that all commits on your local repo are signed by default.
