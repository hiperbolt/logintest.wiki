## Configurating MySQL
• Go to Terminal / Command Prompt (On Windows - Press Win + R, type "cmd")

• Type "mysql -u <youruser> -p" and enter your password

• When in MySQL console, type "CREATE DATABASE logininfo;". Dont forget to put a semi-colon in the end!

• Type "USE logininfo;". You may now exit by typing "quit;"

• Go back to the Command Prompt, and type "mysql -u <youruser> -p logininfo".

• Type "CREATE TABLE credentials (username VARCHAR(20), password VARCHAR(20), created DATE);". This will create 
the table with the correct values.

• You can use "DESCRIBE credentials;" to make sure you did it right.

## Configuring the program
• Download your version of choise ([Terminal](https://github.com/hiperbolt/logintest/blob/master/test.py) or [Graphical](https://github.com/hiperbolt/logintest/blob/master/guitest.py)

• Open it in any text editor (Notepad, Gedit, vim, ...)

• Modify the "cnx" string to match your database acess credentials.

## Sucess! You should have a working logintest! Contact me through bugs for personal help.