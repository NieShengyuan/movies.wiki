[关于大并发mysql连接引起数据库错误OperationalError: (2003, "Can't connect to MySQL server on 'x.x.x.x (99)")分析](http://blog.csdn.net/a657941877/article/details/23350133)

`import MySQLdb

    i = 0
    while True:
        db = MySQLdb.connect(host='127.0.0.1', user='root', passwd='root')
        c = db.cursor()
        c.close()
        db.close()
        print(i)
        i +=1`

`16830
Traceback (most recent call last):
  File "E:/Python/pythonProject/movie/manage.py", line 14, in <module>
    db = MySQLdb.connect(host='127.0.0.1', user='root', passwd='root')
  File "E:\Python\pythonProject\movie\venv\lib\site-packages\MySQLdb\__init__.py", line 86, in Connect
    return Connection(*args, **kwargs)
  File "E:\Python\pythonProject\movie\venv\lib\site-packages\MySQLdb\connections.py", line 204, in __init__
    super(Connection, self).__init__(*args, **kwargs2)
_mysql_exceptions.OperationalError: (2003, "Can't connect to MySQL server on '127.0.0.1' (10048)")

Process finished with exit code 1
`