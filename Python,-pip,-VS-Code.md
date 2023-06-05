# Python Environments with pip
## Windows

cd into the directory where you want to create your environment in. Execute command: `code . `

Open Terminal in VSCode. Create virtual environment (I name it senseoneVE): `python -m venv senseoneVE`

Now there is a new folder being created in the github repo on you pc. You can see that when you list all files and directorys in the repo with:

Now check if the Env has been created. Run the command `ls` in the VS Code terminal. It will prompt something like this:
```cmd
Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-----       10/29/2022   2:28 PM                senseoneVE
-a----       10/29/2022   1:58 PM             12 README.md
```
Now cd into the Scripts folder within the senseoneVE by running the command `cd .\senseoneVE\Scripts\`
If you now list the content with `ls` you will see this:
```cmd
Mode                LastWriteTime         Length Name
----                -------------         ------ ----
-a----       10/29/2022   2:28 PM           2321 activate
-a----       10/29/2022   2:28 PM           1057 activate.bat
-a----       10/29/2022   2:28 PM           1527 Activate.ps1
-a----       10/29/2022   2:28 PM            368 deactivate.bat
-a----       10/29/2022   2:28 PM         102811 easy_install-3.7.exe
-a----       10/29/2022   2:28 PM         102811 easy_install.exe
-a----       10/29/2022   2:28 PM         102793 pip.exe
-a----       10/29/2022   2:28 PM         102793 pip3.7.exe
-a----       10/29/2022   2:28 PM         102793 pip3.exe
-a----       10/29/2022   2:28 PM         522768 python.exe
-a----       10/29/2022   2:28 PM         522256 pythonw.exe
```
Now you have to activate the environment with `.\activate`

Finally we have to select the Python interpreter:

_Press Ctrl + Shirt + P → type in Interpreter → Python: Select Interpreter → The new Virtual Environment should pop up → Select it_

![image](https://github.com/AlexAlbenstetter/Cheatsheets/assets/49395556/56c16988-2ef7-4bd1-8984-3b05fcf61466)


deactivate environment:
`deactivate`

## Linux

create environment:
`python -m venv senseoneVE`

cd into bin

activate virtual environment with:
`source ./activate`

deactivate environment:
`deactivate`


# Python Environments with conda

create conda environment with python 3.8
`conda create -n myenv python=3.8`

activate conda environment
`conda activate curlvenv`

Note: You can install pip packages also in a conda environment, the commands are the same.

Install conda packages e.g. gym: 

`conda install -c conda-forge gym`