### Instructions

1. Install Python 3.6.4
1. Press the Windows icon on your keyboard to search Windows
1. Type "environment" in the search field
1. Go to "Edit environment variables for your account"
1. Click "New" under "User variables for (yourUsername)"
1. Set "Variable name" to "DB_URL" and "Variable value" to (yourDatabaseUrl)
1. Open a new command prompt window and run the following commands:

```cmd
cd Documents\hungry-ke-bot # Or wherever this folder is inside your computer
pip install psycopg2
python upload.py menu.csv
```

You should observe the rows in your CSV file being printed to the terminal.


### Reference screenshots

Step 1
![Download Python](https://i.imgur.com/NU7Er4C.png)

Step 2 and 3
![Search Windows](https://i.imgur.com/qwBHEd9.png)

Step 4
![Create new environment variable](https://i.imgur.com/C8kGC3X.png)

Step 5
![Environment variable values](https://i.imgur.com/Qlz7hzw.png)

Step 6
![Open new command prompt window and run the commands](https://i.imgur.com/NIECIYZ.png)