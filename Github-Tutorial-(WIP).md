This guide will explain the basics of cloning the code from this repository and how to configure your computer to contribute to the project. The sections marked "WIP" are still a work in progress.

# Git Setup

Setting Up Git On Windows
-------------------------

1. Open PowerShell in administrator mode and check if ssh-agent is enabled using the command: 
`Get-Service ssh-agent | Select StartType` 
Check the status return. If it says "disabled" as it does in the example below, you'll need to enable it.

    ```
    StartType
    ---------
    Disabled
    ```
2. To enable ssh-agent, type `Get-Service -Name ssh-agent | Set-Service -StartupType Manual` and hit ENTER.

3. Install [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) on your computer.
4. Open Command Prompt in administrator mode and use the command 

    ```console
    ssh-keygen -t ed25519 -C "your_email@example.com"
    ``` 
5. This will return the message: 

        Enter a file in which to save the key (/c/Users/YOU/.ssh/id_ALGORITHM):
6. Either hit ENTER to use the given directory or enter the path to the directory where you want your ssh keys to be saved and then press ENTER. You will then be prompted with:

    ```
    Enter passphrase (empty for no passphrase): [Type a passphrase]
    Enter same passphrase again: [Type passphrase again]
    ```

    Note that characters being typed for the password prompt will probably not be displayed. Just type it out from memory and confirm the password. This will then generate your ssh key.
7. You can optionally open file explorer and go to the directory where your ssh keys are saved and check if the key files are there. The default key files are `id_ed25519` for the private key and `id_25519.pub` for the public key. Either way, start ssh-agent using 

    ```console
    ssh-agent -s 
    ```
8. Now add your private key to ssh-agent. Note that your private key does not have the `.pub` file extension. Use the command

    ```console
    ssh-add "Path\to\.ssh\Private_key"
    ```
9. Set git to use your ssh key for signing:

    ```console
    git config --global gpg.format ssh

    ``` 
10. Tell git which public key to use for verification with your private key using:

    ```console
    git config --global user.signingkey /PATH/TO/.SSH/KEY.PUB
    ```
    1. Optionally, you can then change your default commit settings so that all commits on your local repo are signed by default:

        ```console
        git config --global commit.gpgsign true
        ```
11. If you haven't already, open file explorer and go to the directory with your keys. Open the public key using a text editor like notepad and copy the contents. Go to your GitHub account settings and go to SSH and GPG Keys.

    ![image](https://user-images.githubusercontent.com/89618353/203224580-b700b44e-6641-4d01-8060-c8238c331198.png)

12. Paste the key into the **key** textbox and select _Signing Key_ under **Key Type**. You can enter whatever title you want, but note that each computer you use to work on GitHub should have its own key, if not for each repository you work on as well, so you should be clear with your key title. Once you've pasted your key, entered your title, and selected **Key Type**, press **Add SSH key**.

    ![image](https://user-images.githubusercontent.com/89618353/203224830-2e4af961-b5f4-4366-9417-e72ece8a57ad.png)

13. Turn on **vigilant mode**
    
    ![image](https://user-images.githubusercontent.com/89618353/204077807-9922d9b3-91d2-44e0-a3cd-c1070018dde6.png)




14. Lastly, configure git with the name and email on your GitHub account.
    ```console
    git config --global user.name "Your Name"
    git config --global user.email "Your_Email"
    ```

15. (Optional but **recommended**) You should create another set of SSH keys using the same steps described in steps 4 to 8 for authenticating pushes. More on this in the [authenticate with SSH section.](# Authenticate Push with SSH)

## Setting Up Git On MacOS 
1. Start on step 3 of the windows setup [windows setup](#setting-up-git-on-windows) and enter the commands into the Mac terminal.

## Setting Up Git On Linux
1. Start with step 3 of the [windows setup](#setting-up-git-on-windows)

    ```console
    eval $(ssh-agent)
    eval `ssh-agent`
    ```
2. Continue using the same commands in a command line terminal until you complete step 6 and create your ssh keys.
3. Enter the following command to start ssh-agent:

    ```console
    eval $(ssh-agent)
    eval `ssh-agent`
    ```
    If this was successful the terminal will return the PID: `Agent pid SOME_NUMBER`

4. Using the same commands as in the Windows set up from step 8, continue until finished.

# Creating a Local Repository By Cloning
In order to be able to make changes to the code and develop changes in your own code editor without affecting any of the existing branches, you'll need to clone the repository onto your computer. This cloned repository is the "local repository" or "local repo" for short, while the repository on GitHub is the "remote repository" or "remote repo." 

1. Open File Explorer and find a directory you would like to clone the repo to or make another folder for this purpose. Once you have done so, open a command line terminal and go to your chosen directory. Then, enter the following command:
    ```console
    git clone https://github.com/UW-Physics-Undergrads-of-2024/SPARC.git
    ```
    The URL link to clone any GitHub repository can be found by clicking on the blue "code" menu and clicking on the copy icon next to the URL.
![image](https://user-images.githubusercontent.com/89618353/203227582-5bd91fcd-7f99-47cf-9c0f-bfa76a5f07f2.png)

2. After the repository is cloned to your computer, you will want to create your own branch. If you want to make a branch of the master branch (with the intention of merging your changes with the master branch) then use the following command:

    ```console
    git checkout master
    git checkout -b NAME_OF_YOUR_Branch
    ```
    If you want to make a branch of a branch, then use:

    ```console
    git checkout NAME_OF_EXISTING_BRANCH
    git checkout -b NAME_OF_YOUR_NEW_BRANCH 
    ```

    Note that `checkout` without the `-b` flag is used to switch between branches, while using the `-b` flag creates a new branch.
    
# Initializing a Local Repository From an Existing Directory
You can also take an existing project you've been working on and turn it into a git repository. 

1. Navigate to the root directory/folder of your project and open a terminal in that directory. Enter the following command:


    ```console
    git init -b main
    ```

    You can replace `main` with whatever name you want for your default branch. By convention, most people use `master` as their main branch. However, since you'll eventually want to sync this with a remote repository which will be created blank with `main` as its default branch name, it's probably best to keep using `main` and then change the name afterward.

2. You now want to tell git which files to track. If you haven't actually created anything yet, skip to step 3. You should first create a .gitignore file so that git doesn't track files that are unique to your development environment or are produced when testing your code, such as virtual python environments and compiled bytecode files. Create a blank file in your root directory and rename it `.gitignore` and open it with a text editor. Wirecat has a [repository](https://github.com/github/gitignore) containing `.gitignore` templates for various project types that already list the most common files you'll want git to not track, and you can copy from these templates to save time. For example, if you're working on a C++ project, you can copy the contents of `C++.gitignore` into your `.gitignore` file. The contents of a `.gitignore` file look like this:

    ```sh
    # Packaging
    lib/
    build/

    # Compiled files
    *.dll
    *.so

    # Development environment
    venv/
    ```

    Just like `Python`, the `#` character denotes a comment. By adding a `/` to the end of a name, you're telling git to ignore everything in any directory named `venv`. If you specify a specific file, just write out its name and extension, such as `file_name.foo`. If you want to ignore any file with a certain extension, add an asterisk to the front of the extension type. E.g. `*.so`. The [full documentation](https://git-scm.com/docs/gitignore) can be found on git's official website.

3. Now that you have told git what files _not to track_, we now need to specify what files we _do want tracked_. These are the files you'll see displayed on Github repositories. Open a terminal in the root directory and input one of the following:

    1. If you want to enter each file manually, use

        ```console
        git add file_name
        ```

        and repeat for every file you want tracked. For files not in the directory your terminal is currently in, use the relative PATH to that file instead. 

    2. If you want to enter all files that aren't listed in `.gitignore` use:
    
        ```console
        git add PATH_to_.gitignore
        git add --all
        ``` 

4. Now git is tracking them, but it hasn't yet saved these changes to its latest "snapshot" of your repository yet. To have git save **any** changes made, use the following:

    ```console
    git commit -m "Short explanation of what was changed"
    ```

    You don't want your commit message to be too long but you also don't want to exclude important details, so it's a good practice to commit regularly and especially before you switch to an entirely different set of work. More on this in the [Updating Your Repository section](#Updating-Your-Repository).

5. Now we want to add the files to Github. Open Github in a web browser and click on your profile picture in the top right corner. ![Screenshot at 2024-05-09 10-02-22](https://github.com/UW-Physics-Undergrads-of-2024/SPARC/assets/89618353/28cfa53c-f39d-4854-97ac-ff2fcfae7e83)

    Navigate to either your repositories or your organizations, depending on whether your are creating a repository for your own personal use or for an organization. Once you've navigated to where you want your repository to be stored, click on the blue _New_ button.

![Screenshot at 2024-05-09 10-06-18](https://github.com/UW-Physics-Undergrads-of-2024/SPARC/assets/89618353/534b17d9-ccb1-4e74-b9cc-ae8c169bc0ea)


6. You'll now be presented with a form to fill out, giving your new repository a name, a description, and several options for files that Github can populate your remote repository with immediately. ![Screenshot at 2024-05-09 10-31-20](https://github.com/UW-Physics-Undergrads-of-2024/SPARC/assets/89618353/17b165c3-162d-40e4-83eb-fdd4b08263e9) 

    Setting the repository to `Private` will ensure that only you and, if your repository is owned by an organization, the administrators of the organization. A README.md file allows you to write a much more detailed summary and documentation for your project that will be displayed below the file directory of your new repository. If you haven't already, you should use option to add a Github template file for your project. Choose what license, if any, you want (the default choice is no license). Then, click on the blue _Create repository_ button. This will create a bare minimal repository on Github's server. 

7. Now you only need to link your local repository to the remote repository. In a terminal in the directory of your local repository, use the following:

    ```console
    git remote add origin URL_for_remote_repository.git
    git branch -M main 
    git push -u origin main
    ```
You should set the URL for the remote repository to the SSH link, but this will require setting up SSH authentication. See the [SSH authentication section below.](#Authenticate-Push-with-SSH)


# Updating Your Repository

1. After making changes to a branch, you can check which files are not as they were in the previous commit using the `status` command:

    ```console
    git status
    ```

    If any changes have not been committed yet, they will be listed in red. For new files that were added or existing files that were edited, use the `add` command:

    ```console
    git add FILE_NAME_OR_PATH_TO_File
    ```

    If any files have been removed you can use the `rm` command. For whole directories that are being removed, add the `-r` flag to recursively use the remove function on all contents of the directory.

    ```console
    git rm FILE_NAME
    ```
    ```console
    git rm -r DIRECTORY_NAME/
    ```

2. Once several changes (preferably of the same type or category) have been made, you can commit your changes so that git is tracking the latest version of your local repository:
    ```console
    git commit -m "Commit message"
    ```

    1. The commit message will preferably follow the [Git Commit Message Standard](https://gist.github.com/turbo/efb8d57c145e00dc38907f9526b60f17). 
    2. For larger commit messages, omit the `-m` flag:
        ```console
        git commit
        ```
        This will open a text editor. Have the subject of the commit (including its tag) take up the top line. The top line will appear in the remote repository the same way a commit made by `git commit -m` would. Add the body explaining the commit below the subject line with one line of whitespace separating the two. When you are satisfied with your commit message, save and close the text editor. If you don't want to use the default __Vim__ editor for Git Bash, you can have set Git to use your text editor of choice using `git config --global core.editor PATH/TO/EDITOR`. In the example below, Git is set to use Notepadd++ which is installed in the default location for a Windows computer.
        ```console
        git config --global core.editor "'C:/Program Files/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin"
        ```
    3. Some IDEs such as PyCharm, VS, and VSCode have built-in git integration. You can use the in-built UI to create commit messages, but the format is still the same as doing it in the terminal or a text editor app: the top line is for the message header that appears beside the file in the most recently pushed version of a branch on the Github server, a blank line separates this header from the body of the commit message, and the full commit message goes underneath to fully explain what changes were made if they were extensive enough to require further explanation beyond the header.


    4. In the repository for this project, all commits to the remote repository must be signed. If you do not have signed commits turned on by default, you'll need to add the `-S` flag. E.g. `git commit -S -m "Commit message"`. Note that this commit message will appear in the remote repository next to every file that was updated or made in the same commit. As such, it's best to make several small commits instead of one large commit so that different files with different changes being made have different commit messages that make it easier to understand the latest changes being made. 

3. Once you are ready to push all of the recent commits on your local repository to the remote repository, use the `push` command. For your first commit on a branch you created in your remote repository, you'll need to tell the remote repository to track your latest branch with the `-u` flag and the `origin` option.

    ```console
    git push
    ```

    ```console
    git push -u origin NAME_OF_YOUR_NEW_BRANCH
    ```

4. For your first push, you'll need to login to GitHub on an internet browser popup that will be generated after you enter the command to push your new branch and track it. Once you have signed in, you can close the browser and your branch will be updated to the remote repository. From here on, as you work on your local repository, continue to add your changes with `git add` and commit your changes with `git commit -m` or `git commit -S -m` if signed commits are not turned on by default, and push your latest changes with `git push`. You don't need to push every commit individually, just make commits for individual files that are changed, and then `git push` will push all of your commits to the remote repository.

    Github now requires you to authenticate your pushes with a Personal Access Token (PAT) rather than your account password if your local branch isn't configured to use SSH authentication keys (note that the setup section's instructions were for configuring a _signing key_, not an authentication key). The PAT is a computer generated password in all but name, and since you will in all likelihood need to save your PAT somewhere that at best is protected by the same level of password protection that you were using anyway, it's better to reconfigure your link to the remote repository to use an SSH authentication key instead. See the [next section down](# Authenticate Push with SSH). 


5. If someone makes a change to the remote repository that isn't reflected in your local repository, you can merge the remote repository with your local repository using `pull`:

    ```console
    git pull
    ```

    Sometimes, due to how windows permission works, particularly if you don't open applications in administrator mode, you'll have a permission error. You will be prompted to enter the following command which will fix the issue:

    ```console
    git config --global --add safe.directory PATH/TO/YOUR/REPOSITORY
    ```

6. Lastly, add branch protections. Go to settings for the repository and then go to branches. Click on **add rule**. 
    
    ![image](https://user-images.githubusercontent.com/89618353/205945866-0e431708-72a3-4806-b830-8e4a031e9e14.png)

7. Add the name of your branch in the textbox labelled **Branch name pattern** at the top of the page. Now select the protections you want to have on your branch. At the very least, add **Require signed commits** and **Require conversation resolution before merging**.

# Authenticate Push with SSH
To switch to using SSH authentication, first you need to generate another SSH key. 

1. Repeat the steps given in [the section for setting up git](## Git Setup) from steps 4 to 8. Note that you'll need to give this new key a separate file name so as avoid overwriting your signing key. Add the public key to your Github account as you did before, but set the key type to `Authentication Key`. Ensure that you follow step 8 and add the new key to your ssh key list.

2. With multiple SSH keys on your ssh-agent, you need to specify which key to use for authentication. Create a blank file in the directory where your .ssh directory and add the following

    ```
    # Authenticate for GitHub account
    Host github.com
	HostName github.com
	PreferredAuthentications publickey
	IdentityFile /Absolute_PATH_to_your_private_authentication_key
	User git
	IdentitiesOnly yes
    ```
Save this file and name it `config`. 

3. Pick the next step based on which situation best describes your use case.

    1. If you already have a local repository linked to a remote repository without using SSH authentication, go to where the link for cloning the repository is located and switch the link to `SSH`.
![Screenshot at 2024-05-09 14-42-38](https://github.com/UW-Physics-Undergrads-of-2024/SPARC/assets/89618353/a63c4092-73b7-4921-ad9b-963478a0bb53) Copy this link and open a terminal in your local repository and use the following:
        
        ```console
        git remote set-url origin SSH_URL
        ```

    2. If you want make a fresh clone of a repository using SSH, repeat the cloning step in [cloning section,]( # Creating a Local Repository By Cloning) but use the SSH url from step 1. 

4. Make some change, commit, and push. You'll be given a prompt about trusting the SSH key. Enter `Yes` and then enter your passphrase for your SSH key. Your push should be authenticated and from now on, you should be able to use the passphrase for your authentication key rather than having to input a PAT.

5. If this didn't work, try cloning the repository using the default HTTP method first, and then resetting the URL to the SSH authentication method using

    ```console
    git remote set-url origin SSH_URL
    ```


# Making pull requests
Pull requests are how we merge different branches together without entering a free for all with people trying to merge their work before everyone else. 
1. When your work is ready to be merged with another branch, go to **Pull requests** click on **New pull request**.

2. Select the base branch and the comparison branch. The base branch is receiving the merge using new additions from the comparison branch. Then click on **Create pull request**.

3. Title your pull request and add an explanation on the changes being implemented in your branch. In the sidebar on the right, select appropriate labels for your changes and add code reviewers. Note that for the _master_, _GUI-dev_, and _Beam-Simulator_ branches one of the code reviewers must be either Kamalesh or Jack. 

4. The code reviewers may make comments on your pull request which you can reply to. The reviewers may suggest changes, and you can update your branch using any agreed upon changes by making the changes on your local repository and pushing a new commit to the remote repository. Your pull request will be automatically updated to the latest commit of your branch. 

5. Once your pull request has been approved and satisfies all other status checks, you can merge the pull request. However, one possible error that can occur is a merge conflict. You will be notified of the conflict and you will need to resolve these conflicts before merging. The UI will direct you on how to edit the files where the conflict is occurring.

# Using CMake (WIP)
Using CMake is a necessary component to building projects from C/C++. It is not practical to do a fully comprehensive review of CMake, particularly when it would just be a repeat of the (extensive and massive) official documentation for CMake. This section will only review the specific elements needed to build C++ libraries with existing CMakeLists.txt files and to create the (very simple) CMakeLists.txt files used in this project. 

## Install CMake
In order to use CMake, you have to [install it](https://cmake.org/install/) first. Once installed, you'll be able to use the `cmake` operator in a terminal and use the CMake GUI. 

### What is CMake?
CMake is a program with its own scripting language to create a build-environment using a directory containing source code. The configuration for CMake, which is what uses the scripting language, is contained within a CMakeLists.txt file. The purpose of the build-environment is that it is equipped with all the necessary configuration files to compile the source code. On MacOS and Linux distributions, the default build environment will use [make](https://www.gnu.org/software/make/manual/make.html). On Windows, the default build environment uses Visual Studio. 

## Building Projects With An Existing CMakeLists.txt 
Projects that need to be compiled are often released (particularly for GitHub repositories) as the raw source code and a CMake file so that users download the source code and build it themselves. It's an easy way to avoid the hassle of cross-building (e.g. the developers use computers with Ubuntu as their OS but want to share their project with people with other Linux distributions or Mac and Windows). To create the build-environment, we can run CMake either through the GUI or in a terminal. 

1. To create the build-environment with the CMake GUI, we select the directory where our source code is located and the directory we are building to. **Never build to the same directory as the source code.** Once that is done, click on configure. When the GUI indicates this process is done, click on generate.
    
    ![image](https://user-images.githubusercontent.com/89618353/204814612-4ad0aff6-ba83-4327-beee-5ba172d71fa4.png)

2. To create the build-environment with a terminal, navigate to the build directory and use the following:
    
    ```console
    cmake PATH/TO/SOURCE_DIRECTORY
    ```
    Sometimes, if the build directory is a subdirectory of the source directory, after navigating to the build directory you can just use:
    
    ```console
    cmake ..
    ```
    The first option is safer, but tutorials on how to build specific projects will often use the second method.

3. Regardless of how you build your build-environemnt, you can now compile the source code. For Mac or Linux users, your build directory will now contain a Makefile, and you can use the following terminal command:

    ```console
    make
    ```

    For Windows users, you will now have a .sln file that you can open with Visual Studios. After opening the .sln (solution) file in VS, press the run button (depending on the mode, it may say "Local Windows Debugger") and it will compile the code for you.
    ![image](https://user-images.githubusercontent.com/89618353/204816578-c962aa7f-ca2b-407d-86af-b2a0facd2901.png)


