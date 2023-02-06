You can always access Iaso's API on your server at /api and you get a more documented version at /swagger/ 


Here is a sample Python script to access it: 

```
import os
import requests

# API setup
server = "https://iaso.bluesquare.org"
creds = {
    "username": USERNAME,
    "password": PASSWORD
}

instances_endpoint = server + "/api/instances/"

# get API token
r = requests.post(server + "/api/token/", json=creds)

token = r.json().get('access')
headers = {"Authorization": "Bearer %s" % token}

# request submissions data
r = requests.get(instances_endpoint,
                 headers=headers)

j = r.json()
```

Most endpoints of Iaso provide exports to csv through the mechanisms provided by the Django Rest Framework (by adding ``format=csv`` to the url) and some of them provide exports to xlsx (``xlsx=true``) and geopackage (``gpkg=true``) formats. 