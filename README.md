# Python-101-Beginner-s-Guide-from-Setup-to-Running-Simple-Programs
Python Beginner Guide
#Introduction

Python is a popular, high-level programming language known for its simple syntax, readability and versatility. It is used in data analysis, artificial intelligence, machine learning, web development, automation and software development.

One of the reasons Python is suitable for beginners is that its syntax is relatively easy to understand, even for someone who has never written code before.

## Understanding Python
Python is an interpreted, general-purpose programming language. This means it can be used for different types of projects, and its code is executed by the Python interpreter.

For example, displaying a message in Python requires only one line,then when you run/execute the code depending withyour editor you are able to see the output.

The code:
`print("Hello, World!")`

Python is useful in several areas:

1. Data analysis: Working with data, generating reports and identifying trends.
2.Artificial intelligence: Building machine learning models and AI applications.
3. Automation: Automating repetitive tasks such as file management and data processing.
4. Web development: Creating websites and web applications.
5.Software development: Developing applications and other software solutions.

### What is need to start using Python:
Before writing our first program, we need a few basic tools.

1. A computer: A Windows, macOS or Linux computer is sufficient.
2. Python: This is the programming language interpreter that executes your code.
3. A code editor or development environment: This is where you write and edit your Python programs. In my case we will use **google colab** and **sublime text editor**, we have other editors such as **Visual studio code** and **Jupyter Notebook**, depending on which enviroment one would like to use.
4. A terminal: This allows you to execute Python programs and interact with your computer using commands, if we use sublime text editor we excute it using **cmd** or **powershell**.

There are several ways to work with Python. In my learning experience, I have used Google Colab, Sublime Text, Windows PowerShell and Command Prompt.

#### Setting Up Python Environment.

There are different ways to get started with Python. We do not necessarily need to install every tool before writing your first program.

The easiest to use is google colab.

1. **Using Google Colab**

**Google Colab** is a cloud-based environment that allows you to write and execute Python code directly in your web browser.

This is particularly useful for beginners because we do not need to install Python or configure a local development environment.

To get started:

Open Google Colab.

1. Sign in using your Google account.
2. Select New Notebook- rename your editor.ipynb, because Jupyter Notebook format.
The .ipynb stands for IPython Notebook.

![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/kalx0j807lwklsrmczih.png)

3. A notebook will open with a code cell.
4. Enter your Python code in the cell.
5. Click the play button beside the cell or press Shift + Enter to execute it.


![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/s1wztkyvut7o29432nk0.png)

`print("Hello, World!")`

![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/e7up4l2fc46af6z79x9d.png)
When we run the cell, Google Colab displays the output directly below the code we wrote code.

The reason we use .ipynb on google colab
Unlike a normal Python file (.py), a Jupyter Notebook allows you to combine:
1. Python code – Write and execute Python statements.
2. Text and explanations – Document what your code does using Markdown.
3. Outputs – Display results immediately below the code.
4. Visualizations – Display graphs, charts and tables.
5. Step-by-step execution – Run individual code cells instead of executing the entire program.

Advantage of Google Colab:
Is that we can save our notebooks to Google Drive and access them from different computers. It is also useful when working on data analysis and machine learning projects.

2. **Installing Python on Windows**

If we want to run Python programs directly on our computer, we need to install Python.

1. Visit the official Python website:https://www.python.org/downloads/.

![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/85rdotidr3tryhej2eay.png)

2. Download the recommended Windows installer.
3. Open the downloaded installer.
4. Select the option Add Python to PATH before proceeding with the installation.

![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/g5bralqcdx3ipgoax5m1.png)

5. Click Install Now and allow the installation to complete.

Adding Python to PATH is important because it allows Windows to recognise Python commands when you execute them through PowerShell or Command Prompt.

To confirm that Python has been installed successfully:
Open Windows PowerShell or Command Prompt.
We run this command:

`python --version`

![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/sobri10gbbk4oitxzunn.png)

3. **Installing Sublime Text**

**Sublime Text** is a lightweight text editor that can be used to write Python programs.
To install it:

1. Visit https://www.sublimetext.com/.
2. Download the Windows installer.
3. Run the installer and follow the installation instructions.
4. Open Sublime Text once installation is complete.

We now proceed to create and edit Python files.

Before editing python files, we will have to create a folder where our **.py** files will be stored and can be recognized by cmd/powershell when running our codes.

Create the folder on your pc:

![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/7tdrygr176r7lxlcbnhg.png)

Run the file location on cmd/ Powershell to confirm it is recognized.

```console
C:\Users\admin> cd downloads
C:\Users\admin\Downloads> cd "Python class"

C:\Users\admin\Downloads\Python class>dir
```
Run each prompt as an indivudual to get the result of your file location.


![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/k56ezbs75v6pqt0obva7.png)

Now that our environment is ready, it is time to write our first Python program.

Open Sublime Text and create a new file called **main.py**, you can name it any how you like with an extension of .py.

![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/57ml2dn91o7i6tkdc8ga.png)

Write this code and save the file.

```python
print("Hello World")
print("Welcome to Python programming.")
```

![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/gmslce8f5f2z273i5tac.png)

To execute it using PowerShell or Command Prompt:

1. Open PowerShell or CMD.
2. Navigate to the folder where you saved your Python file using the cd command.
3. Run the following command:
`python main.py`


![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/by52u6a34zyst4nccc9f.png)

##### Understanding Basic Python Concepts

1. **Variables**
A variable is a name that points to a value stored in the computer's memory. You create the name
once, then use it anywhere you need that value.

```python
name = "Susan"
age = 27
course = "Data Science"

print(name)
print(age)
print(course)
```
In Python, **=**is an instruction: take the value on the right
and store it under the name on the left. 
age = 28 aloud as "age gets 27" or "store 27 in age", same applies name and course in our above example.

Python automatically identifies the type of information assigned to each variable.

2. **Data Types**
Python supports different data types depending on the information being stored.

Some common data types include:
String (str): Used to store text, such as names and addresses.
Integer (int): Used to store whole numbers, such as 10 or 25.
Float: Used to store decimal numbers, such as 15.5.
Boolean (bool): Represents either True or False.

Example:

```python
name = "Susan"
age = 27
height = 5.4
is_learning_python = True

print(type(name))
print(type(age))
print(type(height))
print(type(is_learning_python))
```


![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/k2jt1vskroyrcw5m8dar.png)
The type() function helps identify the data type of a variable.

3. **Arithmetic Operations**
Python is also used as a calculator to perform mathematical operations.

```python
a = 20
b = 5

print(a + b)
print(a - b)
print(a * b)
print(a / b)
```

![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/yj1gppe9klwb230bzcch.png)

Clean messy text with string methods such as .strip(),
.title(),.replace() and ** 
Calculate with 
+,-, *, /, //, % and using these notes in the right order

Basically these are the basics on introduction to Python.

###### Conclusion

Python is a powerful yet beginner-friendly programming language that can be applied in many areas of technology.

Getting started does not require an advanced computer or expensive software. With Python installed, a suitable code editor and access to a terminal, you can begin writing and executing your own programs.

Tools such as Google Colab make it even easier to practise without installing Python locally, while Sublime Text provides a lightweight environment for creating Python files that can be executed through PowerShell or Command Prompt.

The most important part of learning Python is consistent practice. Start with simple programs, understand the errors you encounter and gradually challenge yourself with practical projects.

You do not need to understand everything at once. Start small, keep experimenting and build your confidence one program at a time.

Tools such as Google Colab make it even easier to practise without installing Python locally, while Sublime Text provides a lightweight environment for creating Python files that can be executed through PowerShell or Command Prompt.

The most important part of learning Python is consistent practice. Start with simple programs, understand the errors you encounter and gradually challenge yourself with practical projects.

You do not need to understand everything at once. Start small, keep experimenting and build your confidence one program at a time.
