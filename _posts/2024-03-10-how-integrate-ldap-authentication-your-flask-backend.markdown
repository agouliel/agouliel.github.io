---
layout: post
title:  "How to integrate LDAP authentication in your Flask backend"
date:   2024-03-10 15:21:59 +0200
categories: flask
---
I have used various web frameworks (mostly React and Django). When it comes to backend technologies, I usually prefer C# and .NET solutions. However, if I want to develop a web API quickly (for example to support a mobile app), then it's difficult to beat Flask. For cases like this, I had to find the easiest way to integrate LDAP authentication in Flask.

Let's explore the problem by first installing a sample OpenLDAP server. The best way to do this is of course using Docker. Make sure you have Docker Desktop installed, and then execute the following:
```
docker run -p 389:389 -p 636:636 --name my-openldap-container --detach osixia/openldap:1.2.4
```
This will install a basic OpenLDAP server, which will contain a domain `example.org` along with a user named `admin` (with same password). Go ahead and test the server by executing the following:
```
docker exec my-openldap-container ldapsearch -x -b dc=example,dc=org -D "cn=admin,dc=example,dc=org" -w admin
```
You can execute commands inside the OpenLDAP container by running the below:
```
docker exec -it my-openldap-container sh
```
At this point, you can add another password-protected user:
```
echo "dn: cn=alex,dc=example,dc=org
objectClass: person
cn: alex
sn: goulielmos" > entry.txt

ldapadd -D "cn=admin,dc=example,dc=org" -w admin -f entry.txt

ldappasswd -s welcome123 -D "cn=admin,dc=example,dc=org" -w admin -x "cn=alex,dc=example,dc=org"
```
Now we are ready to create a basic Flask application and integrate LDAP authentication. Let's try the proposed solution first, which is to install the `flask-ldap3-login` package:
```
mkdir flask_test
cd flask_test
python3 -m venv .venv
source .venv/bin/activate
pip install flask-ldap3-login
```
Note that the last command will also install the latest version of Flask automatically, which at the time of writing is 3.0.2. But here is where the problems start. Fire up a Python interpreter and try out your newly-installed package:
```
>>> from flask_ldap3_login import LDAP3LoginManager

Traceback (most recent call last):
  File "/Users/agou/Desktop/flask_test/.venv/lib/python3.12/site-packages/flask_ldap3_login/__init__.py", line 6, in <module>
    from flask import appctx_stack as stack
ImportError: cannot import name '_app_ctx_stack' from 'flask'
```
Yikes! It seems that `flask_ldap3_login` is not compatible with the latest version of Flask. To fix this, quit the interpreter and execute the below:
```
pip install flask==2.2.0
pip install werkzeug==2.2.0
```
Now the package works. Let's try it again, according to the instructions of the official documentation:
```
from flask_ldap3_login import LDAP3LoginManager
config = dict()
config['LDAP_HOST'] = 'localhost'
config['LDAP_BASE_DN'] = 'dc=example,dc=org'
config['LDAP_BIND_USER_DN'] = ''         # or None or 'admin'
config['LDAP_BIND_USER_PASSWORD'] = ''   # or None or 'admin'
ldap_manager = LDAP3LoginManager()
ldap_manager.init_config(config)
response = ldap_manager.authenticate('alex', 'welcome123')
print(response.status)
```
Unfortunately, the authentication always fails for some reason, no matter the combination of `BASE_DN`, `BIND_USER_DN` and `BIND_USER_PASSWORD`. If you have any idea why, let me know in the comments.

But then, the epiphany comes: the real power of Flask is that it allows you to use anything; you are not tied to any specific package. So let's try a different one. Once again, exit the interpreter and execute the below:
```
pip install python-ldap
The go into Python again to try it:

connect = ldap.initialize('ldap://localhost')
connect.simple_bind_s('cn=admin,dc=example,dc=org', 'admin')
```
Thank God this works! Time to write our Flask app. We just need to exit the interpreter and install one more package:
```
pip install flask_httpauth
```
Then create the below Flask app using your favorite editor:
```
# myapp.py
from flask import Flask
from flask_httpauth import HTTPBasicAuth
import ldap

app = Flask(__name__)
basic_auth = HTTPBasicAuth()

@basic_auth.verify_password
def verify_password(username, password):
  try:
    connect = ldap.initialize('ldap://localhost')
    connect.simple_bind_s(f'cn={username},dc=example,dc=org', password) # in other cases you might need domain+'\\'+username
    return username
  except:
    pass

@app.route('/myroute', methods=['POST'])
@basic_auth.login_required
def myroute():
  return basic_auth.current_user()
```
This is just a trivial app with only one route. The route is login-protected, and if it's accessed successfully it just prints the logged-in username.

Let's run the app:
```
flask --app myapp run
```
and try it using curl:
```
curl -u admin:admin -X POST http://127.0.0.1:5000/myroute
```
or with your manually-added credentials:
```
curl -u alex:welcome123 -X POST http://127.0.0.1:5000/myroute
```
It works in both cases. Enjoy your Flask app with the newly-added LDAP integration!