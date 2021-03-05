Our testing structure makes use of two libraries for now: "selenium" and "pytest". Both have been added to the Pipfile. To install the dependencies, simply run:
```bash
pipenv install
```

Alternatively you can install them by running the following commands:
```bash
pip install selenium
pip install pytest
```

Selenium needs the appropriate browser drivers to be able to run. Our tests are mainly based on chrome browser for now. You should download the driver for the version of chrome you have installed (if you have it installed). You can find the drivers [here](https://chromedriver.storage.googleapis.com/index.html). To check your chrome version on Windows, you can run the following command. Open cmd as an administer and enter the following:
```bash
reg query "HKEY_CURRENT_USER\Software\Google\Chrome\BLBeacon" /v version
```

Finally, store the driver you downloaded in a new directory named "drivers" within the "api" directory.

To run your tests I recommend using an IDE such as "Pycharm". For information about running with Pycharm please visit: [Pytest-- Pycharm](https://www.jetbrains.com/help/pycharm/pytest.html)

Alternatively, you can choose to run them using the command:
```bash
python -m pytest tests.py
```

Two environment values are used to determine the behavior of the tests:
* EZRUM_TEST_BROWSER: defaults to "chrome". For now tests in firefox are not implemented but, the variable is left there as a way to possibly scale.
* EZRUM_HEADLESS: defaults to 1. When the variable has a value of 0, selenium driver is not passed the "headless" option and therefore, opens a browser and you can see your tests executing. This is very useful for debugging and learning to use the driver.

[Here](https://www.twilio.com/blog/environment-variables-python) you can learn about environment variables and how to set them.

For more useful information you can visit:
* [Flask Testing documentation](https://flask.palletsprojects.com/en/1.1.x/testing/)
* [pytest documentation](https://docs.pytest.org/en/stable/)
* [selenium for python](https://www.selenium.dev/selenium/docs/api/py/api.html)

Our tests use the Page Object Model (POM) approach to handling selenium. Please observe the "test_pom.py" to see how it is implemented and used within the code. Thanks for reading. Happy testing!


