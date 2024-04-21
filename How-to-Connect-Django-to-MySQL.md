
# Check If You Have Cloned the Repository
Inside the directory you want to clone the [repo](https://github.com/bounswe/bounswe2024group11) to, run **one of these** commands

```bash
# Clone with SSH
git clone git@github.com:bounswe/bounswe2024group11.git

# Clone with HTTPS
git clone https://github.com/bounswe/bounswe2024group11.git

# Clone with GitHub CLI
gh repo clone bounswe/bounswe2024group11
```
If you encounter with a message that says: 
`fatal: destination path 'bounswe2024group11' already exists and is not an empty directory.` you have already cloned the repo.


# Create a virtual environment
**Please note that if you have already created your virtual environment, you may skip to activating the virtual environment.**

We need to create a virtual environment and do all backend-related jobs inside that virtual environment.

```bash
# Change directory to the project's backend directory
cd ./bounswe2024group11/backend


# Create a virtual environment

## On bash/zsh shells (i.e., on macOS and the most of the Linux-based distros)
python3 -m venv venv

## On Windows
python -m venv venv



# Activate the virtual environment


## On bash/zsh shells (i.e., on macOS and the most of the Linux-based distros)
source ./venv/bin/activate

## On Windows
venv\Scripts\Activate.ps1 (Powershell)
venv\Scripts\activate.bat (cmd)
```

# Installing MySQL Client

Before starting development, we need to install MySQL Client. Inside the `./backend` directory:

```bash
# Install MySQL Client
pip install mysqlclient
```

# Configure Django Settings
In your Django project's settings.py file, you need to configure the database settings. Here's an example of how you can configure Django to use MySQL:
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'your_database_name',
        'USER': 'your_mysql_username',
        'PASSWORD': 'your_mysql_password',
        'HOST': 'localhost',   # Or your MySQL server's IP address
        'PORT': '3306',        # Default MySQL port
    }
}

```

# Run migrations
After configuring the database settings, you need to create the database tables by running Django's `migrate` command:
```
python manage.py migrate
```

# Run the app

You can now start your Django development server and test if the connection to the MySQL database is working. Inside the `./backend` directory:

```
# Run the Django project server
python manage.py runserver
```
If everything is configured correctly, your Django application should be able to connect to the MySQL database.

Congratulations! You have connected Django to MySQL.
