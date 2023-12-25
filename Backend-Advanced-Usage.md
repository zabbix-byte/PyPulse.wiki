 **Backend Advanced Usage** 💡

Pypulse is equipped with the capability to seamlessly connect to a backend API and facilitate integration in the most straightforward manner possible.

#  Backend Configuration 🔧

Example of configuration:

```py
import os

from pypulse import Window, Aplication
from pypulse.Template import Template
from pypulse.Controller import Controller, BackendInstance

# Specifying application Route
Aplication.Vars.APLICATION_PATH = os.path.dirname(os.path.abspath(__file__))

# Defining the locations for templates and static files.
Template.TEMPLATE_PATH = os.path.join(Aplication.Vars.APLICATION_PATH, "templates")
Template.STATIC_PATH = os.path.join(Aplication.Vars.APLICATION_PATH, "static")


# Configuring applications
# If you create a new application, make sure to include it here.
Aplication.SetAplication("baseapp")

# Application window settings
APP_SETTINGS = {
    "title": "YourApp",
    "debug": False,
    "debug_file_name": "debug.log",
    "window_size_x": 500,
    "window_size_y": 900,
    "icon_path": os.path.join(Aplication.Vars.APLICATION_PATH, "window_logo.ico"),
}

# Active Backend Controller
Controller.BACKEND_CONTROLLER = True

# Setting Backend Type
Controller.BACKEND_TYPE = "api-restful"

# Backend Controller
Controller.BACKEND_AUTH = {
    "type": "basic",
    "bearer": True,
    "bearer_header": "Authorization",
    "bearer_key": "Bearer",
    "url": "https://api.openai.com/v1/",
}

Controller.CHECK_AUTH_URL = "completions"

# Instancing backend
BackendInstance()

# Initializing window
browser = Window.LoadBrowser(**APP_SETTINGS)
```

### Backend Types 🛠️
- api-restful

### Backend Auth 🔐
- type
    - basic 
       - `Basic authentication is a simple authentication scheme built into the HTTP protocol`
- bearer
   - False or True
      - `Bearer authentication is a method used to secure API endpoints by requiring a valid access token in the request header. In this approach, the client includes a bearer token in the "Authorization" header of the HTTP request to authenticate itself with the server.`
- bearer_header
   - String denoting the header for the bearer key.
       - `{bearer_header}`:`{bearer_key} Token`
- bearer_key
   - String indicating the token prefix.
      - `{bearer_key} Token`
- url
   - Fundamental API Base URL

### Tuning parameters 🎛️
These parameters are employed to customize the backend according to the API requirements, all of this parameters are optional.
- LOGIN_URL
- REGISTER_URL
- LOGOUT_URL
- LOGIN_TOKEN_KEY
- CHECK_AUTH_URL
- AUTH_FAIL_STATUS_CODE

#  Auth methods 🔒
### Token 🔑
The `CHECK_AUTH_URL` configuration must be set in YourApp.py.

```py
from pypulse.View import view
from pypulse.Template import RenderTemplate, Redirect
from pypulse.Controller import set_manual_bearer, authenticated


@view(name="home", path_trigger="/")
def home(request):
    if not authenticated():
       return Redirect("/login")
    return RenderTemplate("index.html")


@view(name="login", path_trigger="/login")
def login(request):
    token = "auth token"
    set_manual_bearer(token)
    if authenticated():
       return Redirect("/")
    return RenderTemplate("login.html")

```

- set_manual_bearer
   - This function allows you to set an access token for the API.
- authenticated
   - This function enables you to verify your access to the API.

### Username & Password 👤🔐
The `LOGIN_URL` configuration is essential and should be set in YourApp.py. Optionally, you may configure `REGISTER_URL` and `LOGOUT_URL` based on the methods you are utilizing.

```py
from pypulse.View import view
from pypulse.Template import RenderTemplate, Redirect
from pypulse.Controller import authenticated, login, logout


@view(name="home", path_trigger="/")
def home(request):
    if not authenticated():
       return Redirect("/login")
    return RenderTemplate("index.html")


@view(name="login", path_trigger="/login")
def login(request):
    is_login = login('username', 'pass')
    if is_login():
       return Redirect("/")
    return RenderTemplate("login.html")


@view(name="logout", path_trigger="/logout")
def logout(request):
    if authenticated():
        logout()
    return Redirect("/login")
```
- login
- logout
- ***register
# Models 🚀
Models serve as the interface for interacting with data.

**Get Data from API**
```py
...
from pypulse.Model import Model, String

class Menu(Model):
    name = String(max_length=100)
    icon = String(max_length=255)

    class Meta:
        target = 'manage/menus/'


@view(name="home", path_trigger="/")
def home(request):
    if not authenticated():
       return Redirect("/login")

    menus = Menu.view.all()
    return RenderTemplate("index.html", {"menus": menus})
...
```

**POST Data from API**
```py
...
from pypulse.Model import Model, String

class Menu(Model):
    name = String(max_length=100)
    icon = String(max_length=255)

    class Meta:
        target = 'manage/menus/'
        method = "post"
        body = None


@view(name="home", path_trigger="/")
def home(request):
    if not authenticated():
       return Redirect("/login")
   
    new_menu = {"name": "new", "ico": "new_ico"}
    menus = Menu.body(new_menu)
    menus = menus.view.all()

    return RenderTemplate("index.html", {"menus": menus})
...
```

### Model Meta 🔍
- target
   - Path to the method you are calling
- method 
   - By default, the method is set to 'get' but you have the flexibility to configure the appropriate method for the endpoint.
- body
   -  This is employed to transmit data to the API.

### Model methods 🔧🔍
- view
   - all
       - Retrieve all data without applying any filters.
   - ***filter: 
       - Retrieve data with filtering.
  
---
*** : Not implemented.