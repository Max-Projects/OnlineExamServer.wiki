0. download OnlineExamServer source stored on GitHub, unzip the django src **(folder: Valkyria)** to the folder you like.

1. install pip: **sudo apt-get install python3-pip**

2. install django 1.8: **sudo pip3 install "django<1.9"**

3. start a django project: **django-admin.py start project mysite**

4. install db: **python3 manage.py migrate**

5. create a superuser: **python3 manage.py createsuperuser**

6. start django server: **python3 manage.py runserver 0.0.0.0:8000**

7. rebuild jar after ip is changed in Config.ip

