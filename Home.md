` ../DCA/PRA/Pr9/git$ git init
 Initialised empty Git repository in /home/jorge/Documents/DCA/PRA/Pr9/git/.git/
 ../DCA/PRA/Pr9/git$ git remote add origin  https://github.com/Potional/PracticaDCAGit.git
    ../DCA/PRA/Pr9/git$ nano README
    ../DCA/PRA/Pr9/git$ cat README 
    1er Commit
    ../DCA/PRA/Pr9/git$ git add .
    ../DCA/PRA/Pr9/git$ git commit -m "Primer Commit"
    [master (root-commit) 7eac42d] Primer Commit
     1 file changed, 1 insertion(+)
     create mode 100644 README
    ../DCA/PRA/Pr9/git$ git push -u origin master
    Username for 'https://github.com': potional
    Password for 'https://potional@github.com': 
    Counting objects: 3, done.
    Writing objects: 100% (3/3), 226 bytes | 226.00 KiB/s, done.
    Total 3 (delta 0), reused 0 (delta 0)
    To https://github.com/Potional/PracticaDCAGit.git
      [new branch]      master -> master
    Branch master set up to track remote branch master from origin.`