
#### Configure your Git Environment
This does the following (if you want to [learn more](http://www.learnenough.com/git-tutorial#sec-prompt_branches_and_tab_completion)) :
- update command-line prompt to include the name of the current branch
- add the ability to fill in Git branch names using tab completion
```console
user:~ user$ curl -o ~/.git-prompt.sh       -OL cdn.learnenough.com/git-prompt.sh
user:~ user$ curl -o ~/.git-completion.bash -OL cdn.learnenough.com/git-completion.bash
user:~ user$ chmod +x ~/.git-prompt.sh
user:~ user$ chmod +x ~/.git-completion.bash
user:~ user$ vi ~/.bash_profile
    i
        ...
        # Git configuration
        # Branch name in prompt
        source ~/.git-prompt.sh
        PS1='[\W$(__git_ps1 " (%s)")]\$ '
        export PROMPT_COMMAND='echo -ne "\033]0;${PWD/#$HOME/~}\007"'
        # Tab completion for branch names
        source ~/.git-completion.bash
    <esc>wq!
user:~ user$ source ~/.bash_profile
```
#### Pull down our Project from GitHub
- we store all our Git repos locally in ~/repos

##### Create a location to store Git repos
```console
[~]$ mkdir repos
[~]$ cd repos
```
##### Create a location to store Git repos for team psyphered
```console
[repos]$ mkdir psyphered
[repos]$ cd psyphered
```
##### Clone the Infrasee repo
```console
[repos]$ git clone git@github.com:psyphered/infrasee.git infrasee
```
#### Ensure you have Python 3.X.X installed
##### Check your Python version 
```console
[repos]$ python3 --version
Python 3.5.1
```
##### Install Python 3.X.X
If you don't see python 3.X.X or better, install Python using homebrew (if you run as non-admin, you'll need to first su to your admin user before running the following.
```console
admin:~ admin$ brew install python3
==> Downloading https://homebrew.bintray.com/bottles/python3-3.5.1.el_capitan.bo
...
==> Summary
🍺  /usr/local/Cellar/python3/3.5.1: 3,438 files, 51.5M
```
#### Configure Python environment for Infrasee project
##### Install virtualenv
```console
[repos]$ pip3 install virtualenv
```
##### Create virtual Python environment
```console
[repos]$ cd infrasee
[infrasee (master)]$ virtualenv venv
```
##### Start using the virtual environment
```console
[infrasee (master)]$ source venv/bin/activate
```
#### Install/Configure Dependencies (i.e. Django)
##### Install Dependencies
```console
(venv) [infrasee (master)]$ pip install -r requirements.txt
```
##### Configure DB
```console
(venv) [infrasee (master)]$ cd infrasee
(venv) [infrasee (master)]$ python manage.py migrate
```
##### Create Admin User
```console
(venv) [infrasee (master)]$ python manage.py createsuperuser
Username (leave blank to use 'cdwood'): admin
Email address: admin@infrasee.com
Password: 
Password (again): 
Superuser created successfully.
```
#### Start your fancy new App!
```console
(venv) [infrasee (master)]$ python manage.py runserver
```

##### Browse Admin pages
http://host:port/admin/

##### Browse API pages
http://host:port/core/api/
