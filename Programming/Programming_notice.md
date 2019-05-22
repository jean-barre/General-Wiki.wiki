### General / iTerm notice

panes / tabs switch:		Cmd + Option + left / right  
panel division:			Cmd + D or Cmd + Shift + D  
search in files:		grep -r string directory  
search files:			find . -name 'filename'  

### Git notice

**Show modified but not indexed**  
$ git diff  

**Show indexed but staged**  
$ git diff --staged  

**Modify and delete a tracked file**  
$ git mv <filename>  
$ rm <filename> && git rm <filename>  
**or if added to the gitignore**  
$ git rm --cached <filename>  

**Show differences between each commits for last <nb> commits**  
$ git log -p -<nb>  

**Review the last commit**  
$ git commit --amend  

**Move file from index repository to working repository**  
$ git reset HEAD <filename>  


**Retrieve all updates on the remote repository: references to branches in order to merge or inspect.**  
$ git fetch <repository_name>  
**See all branches and updates on the remote repository**  
$ git remote show origin  
*work with remotes settings*  
$ git remote rename <old_name> <new_name>  
$ git remote rm <remote_name>  

**Get all updates on the remote server and merge it with local branch**  
$ git pull  
$ git submodule update --init --recursive  
**and right after push my local branch to the remote server**  
$ git push <server_name> <branch_name>  


**Tags**  
**Listing in alphabetical sorting**  
$ git tag  
**Listing with a filter**  
$ git tag -l 'v1.*'  
**Create annotated tags (dedicated to releases)**  
$ git tag -a <tag_name> --> set a tag message  
**Create lightweight tag**  
$ git tag <tag_name>  
**Create an annotated tag for a previous commit**  
$ git tag -a <tag_name> <commit_SHA1>  
**Show tag details**  
$ git show <tag_name>  
**Git do not push tags. It has to be done manually**  
$ git push origin <tag_name>  
**Create a branch from a specific tag**  
$ git branch -b <branch_name> <tag_name>  


**Branches**  
**Listing all**  
$ git branch -v  
**Listing all branches merged / not merged with the current one (HEAD)**  
$ git branch --merged / --no-merged  
**Create a branch pointing to the current commit**  
$ git branch <branch_name>  
**Switch to / Move HEAD to a specific branch**  
$ git checkout <branch_name>  
**Merge my branch with master**  
$ git checkout master  
$ git merge <branch_name>  
**when merging from more than one parent, a merge commit is necessary**  
**Delete a branch**  
$ git branch -d <branch_name>  


**Proper way to request a merge**  
$ git checkout master  
$ git pull origin master  

$ git checkout -b my_new_feature  

*work*  

$ git fetch  
$ git rebase -i origin/master -> pick/squash  
$ git push origin my_new_feature:master  


**Edit a previous commit**  
$ git rebase -i <id of commit n-1>  
**change pick for edit in front of commits to edit**  
$ git add <files>  
$ git commit --amend  
$ git rebase --continue  

**Go back to two commits before**  
$ git reset HEAD^2  

### Vim notice

file switch: 		:edit <filename>  
buffer switch: 		Ctrl + W + l / h  
search in buffer: 	/string			then n for next occurrence, N for previous   
cut & paste:		press v then move to end of selection, press d, then press p where to paste after the cursor  
delete a character:	press x  
delete a word / line:	press dw / dd  
move beginning line:	press ^  
move end line:		press $  
scroll half-screen:	press Ctrl-D / Ctrl-U  

### Other notice

mosquitto:
mosquitto_sub -h test.mosquitto.org -t topic  
mosquitto_pub -h test.mosquitto.org -t topic -m "message"  

