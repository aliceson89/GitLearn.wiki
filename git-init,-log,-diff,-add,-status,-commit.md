Welcome to the GitLearn wiki!


**1. github MAC installation**

cmd : brew install git

I got the error and found the way to resolve it 

error) 
> xcrun: error: invalid active developer path (/Library/Developer/CommandLineTools), missing xcrun at: /Library/Developer/CommandLineTools/usr/bin/xcrun

resolve) 
> % xcode-select --install

**2. git init**

I made the local repo in my local machine -> run git init
.git file is important to control the source version

> % git init
> Initialized empty Git repository in /Users/alice/Documents/gitproject/.git/

> %ls -al
> drwxr-xr-x  3 alice  staff   96 15 Nov 00:34 .
> drwx------@ 9 alice  staff  288 15 Nov 00:33 ..
> drwxr-xr-x  9 alice  staff  288 15 Nov 00:34 .git


**3. git status and git add**
> % git status
> On branch master

> No commits yet

> Untracked files:
>   (use "git add <file>..." to include in what will be committed)
> 	Condition_S04/
> 	DataType_S03/
> 	Operator_S04/
> 	S03_exercise/

> nothing added to commit but untracked files present (use "git add" to track)

[git add] means to upload the file or dir on the stage
what is the stage? the files which are waiting for "commit"

> % git status
> On branch master
> Changes to be committed:
>   (use "git restore --staged <file>..." to unstage)
> 	new file:   text.txt

> Changes not staged for commit:
>   (use "git add/rm <file>..." to update what will be committed)
>   (use "git restore <file>..." to discard changes in working directory)
> 	deleted:    Condition_S04/.DS_Store
> 	deleted:    Condition_S04/.classpath
> 	deleted:    Condition_S04/.project
> 	deleted:    Condition_S04/.settings/org.eclipse.jdt.core.prefs
> 	deleted:    Condition_S04/bin/Main.class


**NOTE : if you want to reset git add or commit, and add the same file name and same content , you should change the file name. 

the lists of [Changed not staged for commit] : will not commit 
Therefore, you should run git add after you revise the files

Compare to the SVN, Git allows you to commit the file selectively. 


**4. git log and diff**

> % git log

**git log -p :  show the details of differences of files**

**--- /dev/null meaning : In the First Commit, S03_DataType.java file was added.**

**git log [commit ID]: print all commit history before commit ID**


**git diff [commit ID1]..[commit ID2] : show the differences b/t commit ID1 and commit ID2**

**git diff : show detailed differences all commits**



**Importance of git log and git diff : this is last chance the developer can check their code before they commit or push the code in Github.**
