## Overview
Notes on overall design of the project

## Python
- `tellmewhen`
    - `core`: this is the guts of it
    - `cli`: cli interaction (using [click](http://click.pocoo.org))
    - `web`: web server (using [flask](http://flask.pocoo.org))

## Statefulness
As much as I don't want to introduce an external dependency my initial thought is to use [PythonRQ](http://python-rq.org) which in and of itself is very lightweight, but requires Redis.  Will probably start with that since I have experience with it and can get going quickly, but may come back and revisit this.