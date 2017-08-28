This is a Python/Flask application running in AWS please have in mind the following considerations:

* AWS eb must be installed.

* Local server must be deployed in a local environment, so use the following command lines once you create the env:

Start the environment:

`source ~/eb-virt/bin/activate`

Export the flask application

`export FLASK_APP=application.py`

Run it!

`flask run`