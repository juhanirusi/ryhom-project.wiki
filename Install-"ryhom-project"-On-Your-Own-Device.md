# How To Install `ryhom-project` Into Your Own Device?

In order to install and make `ryhom-project` work on your own device, you need to do the following:

1. **Fork the repo and clone the project into your own local machine**

2. **Open the project and create a virtual environment, so that the Python packages we'll install will live inside the virtual environment**

> You create the virtual environment by opening the terminal of your IDE, and typing the `pip` command `python -m venv .venv` into the terminal and running it. This should create a `.venv` folder into your parent folder structure!

3. **Make sure that the virtual environment has been activated correctly by closing the current terminal and opening it again...**

> Now, you should see the terminal show your project structure in a similar manner as this --> `(.venv) PS C:\Users\YourUsername\Folder\Folder\GitHub\ryhom-project>`. If it does, you have installed the virtual environment successfully

4. **Next, install the packages the project needs to work properly by running the pip command `pip install -r requirements.txt` in your terminal window.**

> Now, the packages should be installed (including Django), but if you aren't sure, run the pip command `pip freeze` to see what packages are currently installed and compare that to the insides of the `requirements.txt` file.

> You can also make sure that Django has been installed properly by passing the pip command `django-admin --version` into the terminal. This should show the currently installed Django version number.

5.