### Contents:
1. [What is "Version Control Software"?](https://github.com/cmccraw/LiliElbe_EngagedLearners/wiki/Lesson-%233:-Introduction-to-Version-Control-Software#what-is-version-control-software)
2. [Git vs. GitHub vs. GitLab](https://github.com/cmccraw/LiliElbe_EngagedLearners/wiki/Lesson-%233%3A-Introduction-to-Version-Control-Software#git-vs-github-vs-gitlab)
3. [Uploading and Downloading Files on GitHub](https://github.com/cmccraw/LiliElbe_EngagedLearners/wiki/Lesson-%233%3A-Introduction-to-Version-Control-Software#uploading-and-downloading-files-on-github)
4. [Uploading and Downloading Files on GitHub](https://github.com/cmccraw/LiliElbe_EngagedLearners/wiki/Lesson-%233%3A-Introduction-to-Version-Control-Software#uploading-and-downloading-files-on-github)
5. [Markdown](https://github.com/cmccraw/LiliElbe_EngagedLearners/wiki/Lesson-%233%3A-Introduction-to-Version-Control-Software#markdown)
6. [GitHub Vocabulary](https://github.com/cmccraw/LiliElbe_EngagedLearners/wiki/Lesson-%233%3A-Introduction-to-Version-Control-Software#github-vocabulary)
7. [Working with Git at Command Line](https://github.com/cmccraw/LiliElbe_EngagedLearners/wiki/Lesson-%233%3A-Introduction-to-Version-Control-Software#working-with-git-at-command-line)

# What is "Version Control Software"?

"Version control is a system that records changes to a file or set of files over time so that you can recall specific versions later." [git-scm.com](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)

In other words, it is a way to preserve a history of digital _drafts_ that you can revisit or restore at any point. 

# **Git** vs. **GitHub** vs. **GitLab**

- **GIT** is a specific, open source version control software that lets you make and track local file changes and share changes with a remote repository
- **GITHUB** is a cloud-based host for Git repositories; it has free services for open source projects (accessible to the public)
- **GITLAB** is very similar to GitHub, but with more privacy options for projects

Your Engaged Learners work is located on GitHub, where it can be viewed publicly; in this way, it can function as a visible portfolio of the work that you/we are doing!

The full Lili Elbe Digital Archive is stored on GitLab, as some of the files require a bit more privacy. However, the work you do as Engaged Learners on GitHub can be easily transferred to the GitLab space once your work is finalized, since both spaces use Git!

In the meantime, this LiliElbe_EngagedLearners GitHub repo (repository) is _our_ space that prioritizes learning over correctness, where you are welcome to make yourself at home and make mistakes (because we can always undo something with version control!). 

# Uploading and Downloading Files on GitHub
You have the option to work with GitHub directly through the GitHub web interface, or through the command line of your computer. For the simplicity of this class, we will be working with the GitHub web interface; however, if you are up for the challenge, it is a better practice to work through your command line! See [below](https://github.com/cmccraw/LiliElbe_EngagedLearners/wiki/Lesson-%233:-Introduction-to-Version-Control-Software#working-with-git-at-command-line) for instructions re: working with Git through command line. 

## Uploading Files on the GitHub Web Interface
**[Creating a new file directly on GitHub](https://help.github.com/articles/creating-new-files/)**  
1. On GitHub, navigate to the main page of the repository.  
2. In your repository, browse to the folder where you want to create a file.  
3. Above the file list, click "Create new file."  
4. In the file name field, type the file name (avoiding spaces, periods, and special characters) immediately followed by the file extension (`.txt` for plain text, `.md` for markdown, or `.xml` for XML and TEI XML.) To create subdirectories, type the `/` directory separator. **We ask learners to include your Loyola usernames in your filenames.** This will assist the instructors during grading.   
5. On the "Edit new file tab", add content to the file.  
6. To review the new content, click "Preview."  
7. At the bottom of the page, type a short, **meaningful** commit message that describes the change you made to the file. 
8. Below the commit message fields, the default is to add your commit to the current branch. If you're not on the current branch (master), you should select the master branch. 
9. Commit your file to the repository by clicking "Propose new file." 
  
**[Adding an existing file directly on GitHub](https://help.github.com/articles/adding-a-file-to-a-repository/)**    
1. On GitHub, navigate to the main page of the repository.  
2. In your repository, browse to the folder where you want to create a file.  
3. Above the file list, click "Upload files."
4. Drag and drop the file or folder you'd like to upload to your repository onto the file tree. While learners are permitted to upload any file type the interface allows, **we encourage learners to contribute content in plain text, markdown, or markup**. Word documents and pdfs prove to be cumbersome when it comes to later incorporating markdown and markup.
5. At the bottom of the page, type a short, **meaningful** commit message.  
6. Below the commit message fields, the default is to add your commit to the current branch. If you're not on the current branch (master), you should select the master branch.   
7. Click "Commit changes." 

## Downloading Files on the GitHub Web Interface

1. Navigate to the file on GitHub
2. **To copy/paste the file content:** Click the button that says "Raw" in the upper right corner of the file content. This will show you the "raw" text content/code that you may then copy and paste elsewhere.
3. **To download a file:** _Right-click_ on the button that says "Raw" and select "Save Link As..." to save the file to your computer. You can also right-click on the hyperlinked filename (with a blue underline) and select "Save Link As...".

# Markdown 

You should take note that your responses can be "marked up" using [GitHub's markdown syntax](https://guides.github.com/features/mastering-markdown/#syntax). 

On the left is how the text is formatted in markdown; on the right is how it appears when someone visits the GitHub page:

![Image showing markdown and its appearance on the page, via Mozilla.github.io](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/github-markdown.png)
_Source: [Mozilla.github.io](https://mozilla.github.io/open-leadership-training-series/articles/get-your-project-online/the-github-interface-and-markdown/)_

In addition to text styling (like bold, italics, and offsetting quoted text) made available via markdown, you are also able to attach files (images are particularly welcome) and insert emojis anywhere on the interface where commenting is available. 

Please use the [GitHub Help Tutorial on basic writing and formatting syntax](https://help.github.com/articles/basic-writing-and-formatting-syntax/) along with the [emoji cheat sheet](https://www.webfx.com/tools/emoji-cheat-sheet/) to assist in writing an _**engaged**_ response. 

# GitHub Vocabulary

Here are a few Git/GitHub-specific terms that you might encounter (definitions via GitHub's [glossary](https://help.github.com/en/articles/github-glossary), which has more terms for anyone curious!)

* **Branch:**
A branch is a parallel version of a repository. It is contained within the repository, but does not affect the primary or master branch allowing you to work freely without disrupting the "live" version. When you've made the changes you want to make, you can merge your branch back into the master branch to publish your changes. For more information, see "[About branches](https://help.github.com/en/articles/about-branches)."

* **Clone:**
A clone is a copy of a repository that lives on your computer instead of on a website's server somewhere, or the act of making that copy. With your clone you can edit the files in your preferred editor and use Git to keep track of your changes without having to be online. It is, however, connected to the remote version so that changes can be synced between the two. You can push your local changes to the remote to keep them synced when you're online.

* **Collaborator:**
A collaborator is a person with read and write access to a repository who has been invited to contribute by the repository owner.

* **Commit:**
A commit, or "revision", is an individual change to a file (or set of files). It's like when you save a file, except with Git, every time you save it creates a unique ID (a.k.a. the "SHA" or "hash") that allows you to keep record of what changes were made when and by who. Commits usually contain a commit message which is a brief description of what changes were made.

* **Fork:**
A fork is a personal copy of another user's repository that lives on your account. Forks allow you to freely make changes to a project without affecting the original. Forks remain attached to the original, allowing you to submit a pull request to the original's author to update with your changes. You can also keep your fork up to date by pulling in updates from the original.

* **Pull:**
Pull refers to when you are fetching in changes and merging them. For instance, if someone has edited the remote file you're both working on, you'll want to pull in those changes to your local copy so that it's up to date.

* **Push:**
Pushing refers to sending your committed changes to a remote repository, such as a repository hosted on GitHub. For instance, if you change something locally, you'd want to then push those changes so that others may access them.

* **Repository:**
A repository is the most basic element of GitHub. They're easiest to imagine as a project's folder. A repository contains all of the project files (including documentation), and stores each file's revision history. Repositories can have multiple collaborators and can be either public or private.

# Working with Git at Command Line

While most students will be working directly with the GitHub web interface, most developers and project members work with Git at Command Line; this is because it is the most direct and efficient way to collaborate on a large collection of files. 

For those who are daring, here are instructions for how to go about working with Git in command line:

**Set Up Git**
1. Downloading Git Shell: Git is available for download on all three of these platforms: Linux, Mac, and Windows. To download Git on your local machine follow the instructions available on [git-scm.com](https://git-scm.com/). Since platform downloads differ we are not going to go through a step-by-step installation process. *Please note our suggested settings for a Windows installation are as follows: When the download asks about Adjusting your PATH environment, we recommend selecting Use Git Bash only as it provides an unmodified PATH. If the download asks about Configuring the line ending conversations, we recommend choosing the option to Checkout Windows-style, commit Unix-style line endings. For ALL other settings choose the default selection. Once the installation is complete you will be asked if you want a desktop shortcut for Git Bash; make sure the box to create this shortcut is checked.*     

2. Navigating Git: On a Windows installation you will be using the Git Bash command shell and on a Mac installation, you will be using Terminal. The key to working with Git is always knowing where to find your files in the Finder (on Mac) / File Explorer (on Windows) and in the Terminal/Git Bash Shell. So you need to save in a place where you can easily see your files. In your Finder/File Explorer, make yourself a GitHub directory that lives inside Documents (or on your desktop if that is a more logical place for you). Inside the GitHub directory, you will clone each of your project repositories. In the Terminal/Git Bash Shell, you can navigate to your GitHub directory from the computer's root by typing: `cd Documents/GitHub/` if stored in documents or `cd Desktop/GitHub/` if stored on your desktop cd means "change directories" and in the above command you are stepping down into Documents (or Desktop) and into the GitHub folder. Use `ls` to list out the contents of the directory you have stepped down into.  
3. Configuring Git: When you first use your command shell you will need to configure Git to recognize your local computer as a correspondent to your remote GitHub account. Use the following commands to configure your local Git installation (these commands can be done in Terminal/Git Bash Shell without needing to specify a directory):  
`git config --global user.name "YOUR NAME"`   
`git config --global user.email "YOUR EMAIL ADDRESS"`  
*Be sure to use the same email address you used when signing up for your GitHub account. This will add your name and email to a file named .gitconfig in your home directory.* To verify that you entered your information correctly use the command:  
`git config --list.`  
4. Cloning our Repo: You only have to clone a project once, when you first begin to work on it. Cloning is the copying of a project already in existence on the GitHub server to your local computer so that you can begin to work on it. To clone a repo you use one easy command: `git clone`. After git clone, you copy the URL of the repo you wish to clone. In terminal/git bash navigate to your main GitHub folder using `cd`. Then type the following:  
`git clone https://github.com/cmccraw/LiliElbe_EngagedLearners.git`  
Now if you use the command `ls` you should see a new folder called "LiliElbe_EngagedLearners"  
  
**Committing via Command Line**  
*Please see our detailed walk-through here - [Git_BasicCommands.md](https://github.com/cmccraw/LiliElbe_EngagedLearners/blob/master/WIKIandREADMEmaterials/Git_BasicCommands.md)*  
1. Open terminal / command line shell
2. Navigate to repo.
3. `git pull`
4. Make changes.
5. `git status` -- list of changes should be red
6. `git add -A` OR `git add .`
7. `git status` -- list of changes should be green
8. `git commit -m "message here"`
9. `git push`  