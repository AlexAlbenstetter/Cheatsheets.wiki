# Git Commands

## git clone
Clone a repository to your local pc drive with git clone: <br>
`git clone https://github.com/AlexAlbenstetter/RepositoryName.git`

## git status
Shows you in which branch you are currently in: <br>
`git status`

## git add (stage files)
Adds all the untracked files into the staging environment. Now they are ready to be commited. In this example only the file DataCollector.py is being added to the stage environment: <br>
`git add DataCollector.py`

Now check via git status which files are tracked. You will see that only the file DataCollector.py is being tracked: 
```python
$ git status                                                                                                                                                                                                           
On branch main                                                                                                                                                                                                         
Your branch is up to date with 'origin/main'.                                                                                                                                                                          
                                                                                                                                                                                                                       
Changes to be committed:                                                                                                                                                                                               
  (use "git restore --staged ..." to unstage)                                                                                                                                                                    
        new file:   DataCollector.py                                                                                                                                                                                   
                                                                                                                                                                                                                       
Untracked files:                                                                                                                                                                                                       
  (use "git add ..." to include in what will be committed)                                                                                                                                                       
        DatabaseHandler.py                                                                                                                                                                                             
        __pycache__/                                                                                                                                                                                                   
        requirements.txt                                                                                                                                                                                               
        senseone.py                                                                                                                                                                                                    
        senseoneVE/
```

you can also add all files to the stage envrionment:
`git add --all`

## Unstage files
Unstage single file e.g. DataCollector.py: <br>
`git restore --staged DataCollector.py`

Unstage all files: <br>
`git reset HEAD -- .`

## git commit
`git commit -m 'fixed serial module import'`

## git log
to see the past commits, use: <br>
`git log`

## git push
after commiting you have to execute `git push` in ordder to push the commits into the respective branch: <br>
`git push`

## git pull
`git pull`

## git checkout
`git checkout <branch you want to switch to>`

If you get an error, conduct git pull before running git checkout

## git branch
to check on which branch you are currently on





