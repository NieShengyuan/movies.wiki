`sqlalchemy.exc.OperationalError
sqlalchemy.exc.OperationalError: (_mysql_exceptions.OperationalError) (2003, "Can't connect to MySQL server on '127.0.0.1' (10061)") (Background on this error at: http://sqlalche.me/e/e3q8)

Traceback (most recent call last)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\flask\app.py", line 1997, in __call__
return self.wsgi_app(environ, start_response)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\flask\app.py", line 1985, in wsgi_app
response = self.handle_exception(e)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\flask\app.py", line 1540, in handle_exception
reraise(exc_type, exc_value, tb)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\flask\_compat.py", line 33, in reraise
raise value
File "E:\Python\pythonProject\movie\venv\lib\site-packages\flask\app.py", line 1982, in wsgi_app
response = self.full_dispatch_request()
File "E:\Python\pythonProject\movie\venv\lib\site-packages\flask\app.py", line 1614, in full_dispatch_request
rv = self.handle_user_exception(e)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\flask\app.py", line 1517, in handle_user_exception
reraise(exc_type, exc_value, tb)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\flask\_compat.py", line 33, in reraise
raise value
File "E:\Python\pythonProject\movie\venv\lib\site-packages\flask\app.py", line 1612, in full_dispatch_request
rv = self.dispatch_request()
File "E:\Python\pythonProject\movie\venv\lib\site-packages\flask\app.py", line 1598, in dispatch_request
return self.view_functions[rule.endpoint](**req.view_args)
File "E:\Python\pythonProject\movie\app\admin\views.py", line 20, in login
if form.validate_on_submit():
File "E:\Python\pythonProject\movie\venv\lib\site-packages\flask_wtf\form.py", line 101, in validate_on_submit
return self.is_submitted() and self.validate()
File "E:\Python\pythonProject\movie\venv\lib\site-packages\wtforms\form.py", line 310, in validate
return super(Form, self).validate(extra)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\wtforms\form.py", line 152, in validate
if not field.validate(self, extra):
File "E:\Python\pythonProject\movie\venv\lib\site-packages\wtforms\fields\core.py", line 204, in validate
stop_validation = self._run_validation_chain(form, chain)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\wtforms\fields\core.py", line 224, in _run_validation_chain
validator(form, self)
File "E:\Python\pythonProject\movie\app\admin\forms.py", line 50, in validate_account
admin = Admin.query.filter_by(name=account).count()
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\orm\query.py", line 3113, in count
return self.from_self(col).scalar()
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\orm\query.py", line 2866, in scalar
ret = self.one()
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\orm\query.py", line 2837, in one
ret = self.one_or_none()
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\orm\query.py", line 2807, in one_or_none
ret = list(self)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\orm\query.py", line 2878, in __iter__
return self._execute_and_instances(context)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\orm\query.py", line 2899, in _execute_and_instances
close_with_result=True)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\orm\query.py", line 2908, in _get_bind_args
**kw
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\orm\query.py", line 2890, in _connection_from_session
conn = self.session.connection(**kw)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\orm\session.py", line 1035, in connection
execution_options=execution_options)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\orm\session.py", line 1040, in _connection_for_bind
engine, execution_options)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\orm\session.py", line 409, in _connection_for_bind
conn = bind.contextual_connect()
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\engine\base.py", line 2123, in contextual_connect
self._wrap_pool_connect(self.pool.connect, None),
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\engine\base.py", line 2162, in _wrap_pool_connect
e, dialect, self)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\engine\base.py", line 1476, in _handle_dbapi_exception_noconnection
exc_info
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\util\compat.py", line 203, in raise_from_cause
reraise(type(exception), exception, tb=exc_tb, cause=cause)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\util\compat.py", line 186, in reraise
raise value.with_traceback(tb)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\engine\base.py", line 2158, in _wrap_pool_connect
return fn()
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\pool.py", line 403, in connect
return _ConnectionFairy._checkout(self)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\pool.py", line 782, in _checkout
fairy = _ConnectionRecord.checkout(pool)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\pool.py", line 532, in checkout
rec = pool._do_get()
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\pool.py", line 1186, in _do_get
self._dec_overflow()
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\util\langhelpers.py", line 66, in __exit__
compat.reraise(exc_type, exc_value, exc_tb)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\util\compat.py", line 187, in reraise
raise value
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\pool.py", line 1183, in _do_get
return self._create_connection()
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\pool.py", line 350, in _create_connection
return _ConnectionRecord(self)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\pool.py", line 477, in __init__
self.__connect(first_connect_check=True)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\pool.py", line 667, in __connect
connection = pool._invoke_creator(self)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\engine\strategies.py", line 105, in connect
return dialect.connect(*cargs, **cparams)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\sqlalchemy\engine\default.py", line 410, in connect
return self.dbapi.connect(*cargs, **cparams)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\MySQLdb\__init__.py", line 86, in Connect
return Connection(*args, **kwargs)
File "E:\Python\pythonProject\movie\venv\lib\site-packages\MySQLdb\connections.py", line 204, in __init__
super(Connection, self).__init__(*args, **kwargs2)
sqlalchemy.exc.OperationalError: (_mysql_exceptions.OperationalError) (2003, "Can't connect to MySQL server on '127.0.0.1' (10061)") (Background on this error at: http://sqlalche.me/e/e3q8)
The debugger caught an exception in your WSGI application. You can now look at the traceback which led to the error.
To switch between the interactive traceback and the plaintext one, you can click on the "Traceback" headline. From the text traceback you can also create a paste of it. For code execution mouse-over the frame you want to debug and click on the console icon on the right side.

You can execute arbitrary Python code in the stack frames and there are some extra helpers available for introspection:

dump() shows all variables in the frame
dump(obj) dumps all that's known about the object`