Iaso's API is available either at /api or at swagger/ if you prefer that format. 


Here is a sample Python script to access it: 

```
import os
import getpass
import requests

# API credentials
USERNAME = getpass.getpass("username")
PASSWORD = getpass.getpass("password")

# API setup
server = "https://iaso.bluesquare.org"
creds = {
    "username": USERNAME,
    "password": PASSWORD
}

forms_endpoint = server + "/api/forms/"
instances_endpoint = server + "/api/instances/"

# get API token
r = requests.post(server + "/api/token/", json=creds)

token = r.json().get('access')
headers = {"Authorization": "Bearer %s" % token}

# request form data
r = requests.get(instances_endpoint,
                 headers=headers)

j = r.json()
```