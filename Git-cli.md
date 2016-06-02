# Git-cli

## git fetch	
```
git fetch origin master 			 
git log -p master..origin/master  			  
git merge origin/master			
```
	
+ 从远程的origin仓库的master主分支更新最新的版本到origin/master分支上	    
+ 比较本地的master分支和origin/master分支的差别	    
+ 合并内容到本地master分支	    

## git pull	
```git pull origin master```


git fetch是将远程仓库的更新获取到本地仓库，不影响其他区域。而git pull则是一次性将远程仓库的代码更新到工作区（同时也会更新本地仓库）