# Hello there

The first step to do in this little project is to make sure python 2.7 is well istalled:
- Run command prompt window and type : python
After getting a result message confirming its installation browse to the : C:\Python27\Scripts and run your cmd again 
Type 'pip install openpyxl', after it finishes installing type another command 'pip install tkinter' and the final command for now will be 'pip install pyinstaller' i will explain below what these packages stand for.

1-openpyxl: It's a package that allows you to take full control of microsoft excel files by accessing sheets,columns,lines and all the other features.

2-tkinter: This package enables us to run the code via a GUI (an interface) which is user friendly and customizable.

3-pyinstaller: In order to make your code executable by a single file a simple pyinstaller command will do the job.

### Well, after installing these packages, clone the files into the folder where you want to create the excutables, otherwise copy them into C:\Python27\ and the executable will be created automatically inside the C:\Python27\Dist folder.Let's create our .exe then 👍 
-Just navigate to your python script directory. Now, open up your Terminal/Command Prompt in the script directory and, test your python script:
            'pyinstaller --onefile tk.pyw'

### The idea of the application is easy, copy your files to the .exe placement or make a shortcut of this executable where the files are located, run it and fill the fields in this order : 
-Give the name of the two files you want to sum.  
-Give the xlsx output a name .  
-Click the sum button to run and now you have your summed file ! 💯 
