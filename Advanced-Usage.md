 **Advanced Usage** 💡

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
    "title": "Talk with Cletus Spuckler",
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