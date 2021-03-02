The following instructions are useful to setup the flask hello world app.

Before setting up, you should have Python 3 and pipenv installed globally.

From the command line, go to the directory that contains the Pipfiles
```bash
cd api
```

Run the following command to install dependencies to the virtual environment.
 ```bash
pipenv install
```
To run the application, start up the virtual environment, and run the following command. 
```bash
pipenv shell
flask run
```

To exit the virtual environment, run the following command:
```bash
exit
```