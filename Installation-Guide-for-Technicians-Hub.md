To get started with the Technicians Hub project, follow these steps:

## Prerequisites

Before starting, ensure you have the following installed on your system:

- **Python 3.9.7**: Download from [python.org](https://www.python.org/downloads/)
- **Git**: Download from [git-scm.com](https://git-scm.com/)

You can verify Python and Git installations by running:
```bash
python --version
git --version
```

## Installation Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/talakh1798/Technicians-Hub.git
   ```
2. **Navigate to the project directory:**
   ```bash
   cd Technicians-Hub
   ```
3. **Create a virtual environment:**
   ```bash
   python -m venv myenv
   ```
4. **Activate the virtual environment:**
   - On Windows:
     ```bash
     call myenv\Scripts\activate
     ```
   - On macOS/Linux:
     ```bash
     source myenv/bin/activate
     ```
5. **Install the required packages:**
   ```bash
   pip install -r requirements.txt
   ```
6. **Set Up MySQL Database:**

   To set up the MySQL database for the Technicians Hub project, follow the steps below. You can use MySQL Workbench, a graphical interface for managing MySQL databases.

   1. **Download and Install MySQL Workbench:**
      - If you haven't already, download and install MySQL Workbench from the [official website](https://dev.mysql.com/downloads/workbench/).

   2. **Create a New Database:**
      - Open MySQL Workbench and connect to your MySQL server.
      - In the **Navigator** pane, right-click on **Schemas** and select **Create Schema**.
      - Name the new schema `technicianshub` and click **Apply**.
      - Alternatively, you can run the following command in the MySQL Query window:
        ```sql
        CREATE DATABASE technicianshub;
        ```

   3. **Update the `settings.py` file:**
      - Configure the database settings in the `settings.py` file as follows:
        ```python
        DATABASES = {
          'default': {
              'ENGINE': 'django.db.backends.mysql',
              'NAME': 'technicianshub',  # The name of your database
              'USER': 'your_mysql_username',  # Your MySQL username
              'PASSWORD': 'your_mysql_password',  # Your MySQL password
              'HOST': 'localhost',  # Host where your MySQL database is running
              'PORT': '3306',  # Default MySQL port
          }
        }
        ```
      - **Note**: 
          - Ensure your MySQL server is running, and you have the correct credentials (`your_mysql_username` and `your_mysql_password`) to access the 
            database.
          - The database name (`technicianshub`) can be changed, but make sure it matches the name you set in your `settings.py`.

7. **Run migrations to set up the database:**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```
8. **Create a superuser:**  
   Creating a superuser account is essential for accessing the Django admin interface, where you can manage the application's data and settings.
   ```bash
   python manage.py createsuperuser
   ```
   - Follow the prompts to set up a username, email, and password.
   - Once created, you can log in through the login page at [http://127.0.0.1:8000/admin](http://127.0.0.1:8000/admin) to access administrative functionalities.

9. **Run the development server:**
   ```bash
   python manage.py runserver
   ```

10. **Open your browser and navigate to:**
    ```
    [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
    ```
    - You can log in as the superuser through the Django admin page at:
      ```
      [http://127.0.0.1:8000/admin](http://127.0.0.1:8000/admin)
      ```


