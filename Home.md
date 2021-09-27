# 🎊 Welcome to the Dashmap wiki!
### Overview
##### What is Dashmap?
DashMap is an open source web platform that gathers, analyses and visualises urban data.

##### What is Dashmap made of?
DashMap is an isolated Plot.ly.Dash app wrapped in a parent Flask app. This allows utilizing the highly customizable Flask app to serve the Plotly dashboards without paying a hefty fee for Dash Enterprise license. You get the best of both worlds. The ease of creating dashboards with Plotly and the rich features of Flask. Of course, there are tradeoffs but for the current scale of the application, these are insignificant.
##### Pros:
- Flask and Dash apps can be modified, styled and developd separately!
- Quick dashboards with Plotly/dash
- All Flask features (Flask-Login, Flask-Admin, Flask-Assets).
##### Cons:
- Performance
- Python infused front end is not ideal.

---

### Installation
Set up a virtual environment:
```
python3 -m venv venv
```


Activate the virtual environment:
```
source venv/bin/activate
```

Install requirements.txt
```
pip install -r requirements.txt
```
You're all set!

---

### File structure
```
dashmap.io
│   README.md
│   main.py                      # Main app
│   gunicorn_config.py           # gunicorn configuration file
│   requirements.txt
│   LICENSE
└───tests                        # Unittests
│   │   test_basics.txt          # Basic response checks
└───website                      # Main website  folder
│   │   __init__.py              # Initializes all apps and cinfigurations 
│   │   views.py                 # Flask app views
│   └───dashmap                  # Dash app folder (see below)
│   └───data                     #  Datasets 
│   └───static                   #  Static assets for the Flask app
│   └───templates                #  html templates utilized by Flask 
│       │   base.html            #  base templates for all pages
│       │   home.html            #  Home page 
│       │   support.html         #  Support page

# Dash app
└───dashmap                       # Dash app folder
│    └───assets                   # Staic assets for The Dash app
│   map.py                        # Initizalizes the Dash app inside flask
│   map_callbacks.py              # Initizalizes the callbacks for Dash app 
│   map_graphs.py                 # Initizalizes non-callback generated graphs for dash app
│   map_layout.pyy                # Defines the basic app layout
```
---

### Contributing

---

### TODO

---

### Other

---