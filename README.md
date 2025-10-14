# clonig         





























































*setting up git repository:- 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~ (main) 
$ git config --global --unset user.name 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~ (main) 
$ git config --global --unset user.email 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~ (main) 
$ git config --global user.name Durgesh-20 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~ (main) 
$ git config --global user.email malidurgesh276@gmail.com 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~ (main) 
$ git config --list 
diff.astextplain.textconv=astextplain 
filter.lfs.clean=git-lfs clean -- %f 
filter.lfs.smudge=git-lfs smudge -- %f 
filter.lfs.process=git-lfs filter-process 
filter.lfs.required=true 
http.sslbackend=schannel 
core.autocrlf=true 
core.fscache=true 
core.symlinks=false 
pull.rebase=false 
credential.helper=manager 
credential.https://dev.azure.com.usehttppath=true 
init.defaultbranch=master 
user.name=Durgesh-20 
user.email=malidurgesh276@gmail.com 
core.repositoryformatversion=0 
core.filemode=false 
core.bare=false 
core.logallrefupdates=true 
core.symlinks=false 
core.ignorecase=true 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~ (main) 
$ mkdir dmproject 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~ (main) 
$ cd dmproject 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~/dmproject (main) 
$ git init 
Initialized empty Git repository in C:/Users/IMRDCOPM112/dmproject/.git/ 
*Creating and committing changes:- 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~/dmproject (master) 
$ touch file page.txt 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~/dmproject (master) 
$ ls 
file  page.txt 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~/dmproject (master) 
$ git add page.txt 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~/dmproject (master) 
$ git status 
On branch master 
No commits yet 
Changes to be committed: 
(use "git rm --cached <file>..." to unstage) 
new file:   
page.txt 
Untracked files: 
(use "git add <file>..." to include in what will be committed) 
        file 
 
 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~/dmproject (master) 
$ git commit -m "successfully committed file page.txt" 
[master (root-commit) 9d223f1] successfully committed file page.txt 
 1 file changed, 0 insertions(+), 0 deletions(-) 
 create mode 100644 page.txt 
 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~/dmproject (master) 
$ *setting up git repository:- 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~ (main) 
$ git config --global --unset user.name 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~ (main) 
$ git config --global --unset user.email 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~ (main) 
$ git config --global user.name Durgesh-20 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~ (main) 
$ git config --global user.email malidurgesh276@gmail.com 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~ (main) 
$ git config --list 
diff.astextplain.textconv=astextplain 
filter.lfs.clean=git-lfs clean -- %f 
filter.lfs.smudge=git-lfs smudge -- %f 
filter.lfs.process=git-lfs filter-process 
filter.lfs.required=true 
http.sslbackend=schannel 
core.autocrlf=true 
core.fscache=true 
core.symlinks=false 
pull.rebase=false 
credential.helper=manager 
credential.https://dev.azure.com.usehttppath=true 
init.defaultbranch=master 
user.name=Durgesh-20 
user.email=malidurgesh276@gmail.com 
core.repositoryformatversion=0 
core.filemode=false 
core.bare=false 
core.logallrefupdates=true 
core.symlinks=false 
core.ignorecase=true 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~ (main) 
$ mkdir dmproject 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~ (main) 
$ cd dmproject 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~/dmproject (main) 
$ git init 
Initialized empty Git repository in C:/Users/IMRDCOPM112/dmproject/.git/ 
*Creating and committing changes:- 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~/dmproject (master) 
$ touch file page.txt 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~/dmproject (master) 
$ ls 
file  page.txt 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~/dmproject (master) 
$ git add page.txt 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~/dmproject (master) 
$ git status 
On branch master 
No commits yet 
Changes to be committed: 
(use "git rm --cached <file>..." to unstage) 
new file:   
page.txt 
Untracked files: 
(use "git add <file>..." to include in what will be committed) 
        file 
 
 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~/dmproject (master) 
$ git commit -m "successfully committed file page.txt" 
[master (root-commit) 9d223f1] successfully committed file page.txt 
 1 file changed, 0 insertions(+), 0 deletions(-) 
 create mode 100644 page.txt 
 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~/dmproject (master) 
$ git remote add origin https://github.com/Durgesh-20/practice1.git 
 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~/dmproject (master) 
$ git push origin master 
info: please complete authentication in your browser... 
Enumerating objects: 3, done. 
Counting objects: 100% (3/3), done. 
Writing objects: 100% (3/3), 228 bytes | 228.00 KiB/s, done. 
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0) 
remote: 
remote: Create a pull request for 'master' on GitHub by visiting: 
remote:      https://github.com/Durgesh-20/practice1/pull/new/master 
remote: 
To https://github.com/Durgesh-20/practice1.git 
 * [new branch]      master -> master 
 
IMRDCOPM112@IMRDCOMP112 MINGW64 ~/dmproject (master) 
$ git push origin master 
info: please complete authentication in your browser... 
Enumerating objects: 3, done. 
Counting objects: 100% (3/3), done. 
Writing objects: 100% (3/3), 228 bytes | 228.00 KiB/s, done. 
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0) 
remote: 
remote: Create a pull request for 'master' on GitHub by visiting: 
remote:      https://github.com/Durgesh-20/practice1/pull/new/master 
remote: 
To https://github.com/Durgesh-20/practice1.git 
 * [new branch]      master -> master
