# 常见问题
- 如何查看日志:

loonflow日志的路径是在配置文件里面的，如果是是通过python manage.py runserver启动的，那么先从manage.py中找到当前使用的配置文件路径，然后找到配置文件中日志路径。如果是通过uwsgi部署的，那么找到wsgi.py中使用的配置文件，找到对应配置文件中的日志路径。日志路径默认是当前loonflow启动用户的所在根目录下的loonflow.log文件。 

- 处理人类型与处理人
