# Instructions
* Make sure the dependencies are met on your system
  1. The version of Python is given in [runtime.txt](https://github.com/Arihant-Joshi/localeAIClient/blob/master/runtime.txt).
  2. The dependencies are given in [requirements.txt](https://github.com/Arihant-Joshi/localeAIClient/blob/master/requirements.txt). This can be done using the pip command as-
```bash
pip install requirements.txt
```
* Running the Code
  1. Run cli.py file
       ```bash
       python3 cli.py
       ```
  2. Give credentials to the Database. Currently, these credentials can be used-  username: djAdmin  password: locale.ai  This starts the CLI, which can be used to access the django API.
  3. This supports the following commands-
     * GET - Gets data from the database. Specify the 