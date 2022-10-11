# Git
Git is a specific open-source distributed version control system created by Linus Torvalds in 2005. Git is mainly used in the software world. With this platform, the software engineers can track the history of Project, collaborate together and share knowledge. By saying distributed version control system it means that the entire codebase and history is available on every developer’s computer, which allows for easy branching and merging.
# GitHub
Github is a cloud-based Git repository hosting service used for storing, tracking and collaboration on software projects. With this platform, the developers can easily upload their own code file and collaborate with other developers or project engineers on open-source projects. Essentially, with number of features of Github, the developers can easily utilize Git for version control and collaboration. 

In complex and huge software development projects, anybody can make collaborations and improvements to the product without affecting the other colleagues’ studies in Github. In case of any failure, the track of the history can be performed and re-loaded again which is a really crucial advantage.
# Common Git Commands
### Initializing a repository
* git init
### Staging files
* git add file1.js 
### Stages a single file
* git add file1.js file2.js # Stages multiple files
* git add *.js # Stages with a pattern
* git add . # Stages the current directory and all its content
### Viewing the status
* git status # Full status
* git status -s # Short status
### Committing the staged files
* git commit -m “Message” # Commits with a one-line message
* git commit # Opens the default editor to type a long message
### Skipping the staging area
* git commit -am “Message”
### Removing files
* git rm file1.js # Removes from working directory and staging area
* git rm --cached file1.js # Removes from staging area only
### Renaming or moving files
* git mv file1.js file1.txt
### Viewing the staged/unstaged changes
* git diff # Shows unstaged changes
* git diff --staged # Shows staged changes
* git diff --cached # Same as the above
### Viewing the history
* git log # Full history
* git log --oneline # Summary
* git log --reverse # Lists the commits from the oldest to the newest
# Wikidata 
Wikidata is a free and open-source knowledge database and this can be easily read and edited by humans and machines. 
Wikidata can be accepted as a central storage for the structured data of its Wikimedia sister projects including Wikipedia, Wikivoyage, Wiktionary, Wikisource, and others.

The repository of Wikidata consists of number of items, each one having a label, a description and any number of aliases. These items in repository are uniquely identified by a Q followed by a number. Below, an scheme of an item in Wikidata repository is illustrated as an example.
Below, an scheme of an item in wikidata is illustrated as an example.

![image](https://user-images.githubusercontent.com/115533241/195052289-85b0046e-a8b9-4dc2-9186-b35e1ae0fdd9.png)

In order to use Wikidata in the software and retrieve all the required data in the system, Wikibase API can be integrated to the project. 