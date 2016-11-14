## Ubuntu

0. download OnlineExamServer source stored on GitHub, unzip the django src **(folder: Valkyria)** to the folder you like.

1. install pip: **sudo apt-get install python3-pip**

2. install django 1.8: **sudo pip3 install "django<1.9"**

3. start a django project: **django-admin.py startproject mysite**

4. install db: **python3 manage.py migrate**

5. create a superuser: **python3 manage.py createsuperuser**

6. start django server: **python3 manage.py runserver 0.0.0.0:8000**

7. rebuild jar after ip is changed in Config.ip

## macOS
macOS doesn't have `apt-get`. 
There is a package manager called [Homebrew](http://brew.sh/index_zh-tw.html) that is used instead.

1. install Homebrew: `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

2. install pip: `easy_install pip`

3. install django1.8: `pip install "django<1.9"`  
   (As of django1.10, the `patterns` module has been removed, must be install 1.9 or previous version)

(4, 5, 6, 7, and 8 as above)