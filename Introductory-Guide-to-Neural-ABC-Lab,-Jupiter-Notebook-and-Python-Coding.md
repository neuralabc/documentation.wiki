Introductory Guide to Neural ABC Lab, Jupiter Notebook and Python Coding

## Hello World! Welcome to the Neural ABC(Architecture, Behaviour and Connectivity) laboratory led by Dr. Christopher Steele!

The goal of the following page is to create a reference guide that can help others with their coding knowledge and knowhow. 

This page is created as a form of 'living document' in that individuals are encouraged to add any code, references or findings that they find are helpful while working in this lab, as they examine any and all cool, new (and maybe even surprising) questions and ideas within the field of computational/cognitive neuroscience and computer science. 

We hope that you find this resource useful!

The guide is separated into the following chapters (with the hope that more sections will by added by lab members over time):

1. Getting you started: What are Linux commands and Jupyter Notebook? 
2. What is Python? How do I use it?
3. Reference sites for modules, functions, and other pages or "what do I do now?"

NB: The following information derives from the work conducted by those at the following websites/links with some modified examples:

* https://www.howtogeek.com/412055/37-important-linux-commands-you-should-know/
* https://www.youtube.com/watch?v=vAdR-M9H_1w
* https://www.geeksforgeeks.org/python-programming-language/
* https://www.youtube.com/watch?v=rfscVS0vtbw
* https://swcarpentry.github.io/python-novice-inflammation/
* https://towardsdatascience.com/jypyter-notebook-shortcuts-bf0101a98330 (CHECK THIS OUT FOR COOL JUPYTER NOTEBOOK Tricks of the Trade!)
* https://www.dataquest.io/blog/jupyter-notebook-tips-tricks-shortcuts/ (REALLY GOOD RESOURCE FOR Tips and Tricks in Python)
* As well as notes from Data Scientifique (Nov, 2019)

**Chapter 1: Getting you started: What are Linux commands and Jupyter Notebook?**

To begin with, one can access the NeuralABC lab both using the computers in the stations (3 labs) at the university or at home. How can one access this at home? Well, using a VPN of course. To set up VPN, follow these steps (based on a real email from IITS Concordia 2019 and 2020):

1. Download the VPN from the Forticlient website: https://forticlient.com/downloads
2. Click on the gear in the top right corner -> Add a new Connection
3. Then for VPN select: SSL-VPN
4. Add settings:
* Connection Name: Concordia VPN
* Description select: (blank)
* Remote Gateway type: vpn.concordia.ca
* Customize port type: 443
* Client Certificate select: None
* Authentication select: Prompt on login (click on that) 
* Hit Save

Following these steps, click on network and add the following information (under advanced settings):

Under DNS, add the values:
132.205.7.51 and 132.205.1.1 (in DNS servers under iPv4 or iPv6 addresses) and concordia.ca (under Search Domains)

Click on OK, and SAVE your settings. Disconnect and Reconnect YOUR WIFI NOW (only need to do so once)

Then, sign into your account (NETNAME and password) from home. To access the computer system from a personal laptop or at home, go onto your konsole(Linux) or Terminal (Mac) and write:
``ssh your_file_lab_name@neuralabccs01``
Then type in your password. 

You can now access your files. FOR MORE INFORMATION ON HOW TO ACCESS JUPYTER NOTEBOOK FROM THE VPN SEE: 

* # *Forward port from server for to ssh connection to Jupyter (or other) located on the side bar*

Now, say that you want to add a file: 

To change your password write:

`passwd`; then select a new password.  

To access Python language right away, be sure to type:
`ipython`

To exit ipython, write `exit`

_**Cool Linux commands**:_

1) To log onto computer and access files:

1. Type in username and password (KEEP THEM SAFE)
2. Go onto console
3. Type: 
* ``cd /data``
* ``cd neuralabc/``
* ``cd (YOUR_FILE_NAME)``
* ``ll`` (Find your file). 
* ``cd FILE/``
* ``module load anaconda3``
* ``module load MODULE_OF_INTEREST`` (i.e DFA) - if you're working with a 
* ``jupyter notebook``

* Note: To go back, write = ``cd ..``

* To stop = control Z
* To bring back into foreground = `fg`
* If at any time you need to quit a program = control C

**Cool Linux Commands Part 2_**

1) ``killall`` – used to forcequit any applications. i.e. ``killall INSERT_PROGRAM_NAME_HERE``. 

This is a last resort – why? Killall literally quits everything. The program has to be running under your account. If it’s opened using a root, can use ``sudo killall``.

*For our purposes however, killall and kill CAN DAMAGE THE SYSTEM - so use Control C to be on the safe side.

2) ``cd`` DIRECTORY – brings you into the next region of your directory (follow the root).

3) ``touch`` – used to create files. i.e. file1.txt 

Can also create multiple files. i.e. ``touch file2.txt file3.txt``

*There is however an easier way to make a file(s); see below in Linux command #15

Touch can also modify the access time on a file. This can be useful when using backup programs. 

To touch multiple files, use ``touch *.FILE TYPE`` (i.e. txt). 

Touch can also be used to create flag files – namely files that tell the system to do something. It is just a file with a name. But can be helpful to do “fsck” procedure at bootup – to check that all the files in a directory are safe. 

i.e. ``sudo touch`` or ``sudo forcefsck``

4) ``ls`` = list. Allows you to see all the files in a directory. To see the long list of details: 

USE: ``ls -l``

5) To clear all previous text (to start fresh) use ``clear``

6) ``which`` – tells you where a program is on a computer. Also useful for a script – helps to create a path. 

Write: ``which FILENAME``

7) To look for a browser: “ping www.WEBPAGE NAME.com -c 3”.

What does c3 do? Well, if you just run ping, it’ll continue multiple times. 

8) To stop a program use: ``^C``

9) ``less`` 

This is useful in that it helps to read files (txt). 

To get out of a file, use ``q`` for quit. 

10) To list a drive to find whether a drive is connected to a system use: “Sudo blkid”. To reuse sudo (to act as the admin proviledges for the file) – use “sudo -s”. But this is dangerous, so be careful (you are loged as root, but if you use the wrong command, i.e. like messing up a letter in a command, can make a lot of damage).
 
11)  To switch and become another user: ``su NAME_OF_PERSON``. Then use password. 

To get into account fully, use ``cd ~``. To return to yourself, use ``exit``. 

12) ``sudo reboot``

Used to restart a system due to updates or if the desktop quits. 

13) ``sudo shutdown -h now`` – shuts down the system. 

Useful – can give a time to shutdown. 

i.e. if you want 15 mins: ``sudo shutdown -h 15``

To get out of this: ``sudo shutdown -c``

14) An often useful command = ``man``. This opens up the entire **manual page** for any command on your system. Gives you the basic information for a process for reference. This can be useful for syntax. No ``man`` page (like a man cave for Linux commands...don't mind the pun too much) exists for all commands; i.e. cd. 

15) To rename a file or move things: Use: ``mv ORIGINAL_FILE_NAME NEW_NAME``

a. To remove an empty file = ``rmdir FILE_NAME``

b. To create a new file (similar to touch mentioned earlier) = ``mkdir FILE_NAME``

**_What is Jupiter Notebook?_**

One can think of Jupiter notebook as a platform for running Python code. Where does the script in Python code live? It’s saved on my computer on my root folder. Files are organized in a hierarchical structure (like roots of a tree). The biggest structure is known as the root. However, one can also file save as wherever you want (creating other paths to get to all your stored data).

**Chapter 2: What is Python? How do I use it?**

Python is a computer language that is HIGHLY useful both in computer science and computation neuroscience. The following will provide an introduction to some of the basics of Python. 

*Part. 1: Hello World*

To print a script, write: print(“Hello World”)

The main idea of Python is that it is a language. Hence, one must know the basics in order to use the coding programs to instructions! More code = more complex the task.

How to write a basic program: To draw a shape:	print(“           |”)
							print(“          /|”)

NOTE: The computer executes each code **in order**. **Hence, must be careful**!

Variables: Container to store information (either script or number). 

Using a container makes it much easier to store information and manage them.

To use a variable, let’s say that we have a text. Running it gives us:

i.e. print(“To be or not to be, ”)
      print(“that is the question.”)
      print(“To die to sleep no more,”)
      print(“to sleep perchance to dream.”)

But say that one wanted to play a game of MadLibs where they wanted to change a word in the story. i.e. ‘be’. One could manually always change the word. Or, one could change the word ‘be’ to a variable; doing so makes the task faster and more precise:

character_word (underscore is preferred in python for variable names) = “be”
second_word = “sleep”

We can now replace the variable inside of the statement. How?

print(“To ” + character_word + “or not to ” + character_word + “, ”)

There you have it! So we have the text + the value of our variable that can be directly edited; altogether making our game of MadLibs possible. Notice the small spacings and the quotes of the comma, however, to ensure that the script can be fully defined. 

If you need to store different information after, just change the value inside of the variable. 

i.e. 
character_word = “be”
print(“To ” + character_word + “or not to ” + character_word + “, ”)
character_word = “cry”
print(“To ” + character_word + “or not to ” + character_word + “, ”)

So far, we have been working with strings; this is simply plain text. 

Another form = numbers. To store numbers in a variable, you don’t need quotation marks. Can use whole or decimal numbers. 

Boolian numbers = 0 or 1. Namely, TRUE or FALSE information. 

i.e. is_male = ``TRUE`` or ``FALSE``
Working with strings in Python: 

print(“hello world”).

But say that you wanted to have this on two different lines: 
print(“hello\nworld”)

To add a backslash = print(“hello\world”)
To add a specific punctuation mark (i.e. “) = print(“hello\”world””)

In addition, can create a string variable:

Phrase = “I can’t get”
print(phrase)

This would give you ``“I can’t get”``. 

But can also add other information through a process known as concatenation = adding (upending) details to your script.

i.e. ``print(phrase + “ no satisfaction”)``

There you go! You’re now both a pro at typing strings as well as at typing rock lyrics from the 60s.

Can also use functions (a code that performs a task for us). i.e. to modify a string and to give information for us. 

To have all strings in lower case: print(phrase.lower())
Similarly to upper case: print(Phrase.upper())
To check whether all the strings are upper or lower = print(phrase.isupper())

To do both at once: 
print(phrase.upper().isupper())

To figure out the length of the string: print(len(phrase))
To get individual characters in a string: print(phrase[0]). 

NOTE: STRINGS BEGIN AT ZERO in Python. 

Another function: print(phrase.index(PARAMETER = value of a function i.e. “can”).If nothing is there, you get an error response.

Print(phrase.replace(“can’t”, “can”))
This last function directly replaces one word with another. 

Working with numbers – WHERE THE WORK BEGINS!

Operation = print(#)
 Can also do decimals and basic arithmetic. To make more complex mathematical operations, can use BEDMAS. 

Another cool operation for the remainder = 

print (10 % 3). 

This gives the remainder of the division of 3 into 10. 

Can also define a variable. i.e num = 5

To convert into a string = print(str(num)). 

Can also use functions. The most common will follow. 

1. 1)	print(abs(num)). For absolute number.
2. 2)	Print(pow(3,2)) = 3 to the power of 2. 
3. 3)	Print(max(4,6)) = tells you the higher number.
4. 4)	Print(min(4,8)) = gives the lowest number.
5. 5)	Print(round(3.7)) = rounds the number. 
6. 6)	from math import* = Used for more complicated mathematics. (all of these functions are also available by importing [numpy](https://numpy.org/), which deals more effectively with multidimensional data)
    * a.	print(floor(3.7) = takes the lowest number
    * b.	print(ceil(3.7) =  takes the highest number
    * 7)	print(sqrt(36)) = square root functions
*More math functions on Python. 

Getting input from users: 

Input(ADD USER PROMPT; information used to access the info) i.e. “Enter your name: “)
Can use this as a variable. i.e. name = input(name)
name = input(“Enter your name: “))
age = input(“Enter your age: “))

i.e. print(“Hello” + name + “! You are ” + age”

A cool example: Creating a little function. 

Num1 = input(“Enter a number: “)
Num2 = input(“Enter another number: “)
Result = num1 + num2:
Print(result) 

But this doesn’t work. Why? Because Python interprets the above statement as a string. 

To get to a whole number, use: 

Result = int(num1) + int(num2)
*int function works for whole numbers. 

To use numbers as whole numbers, use the function of float(num1) + float(num2). 

Here’s a fun example: How do you make a sequence that selects odd numbers from 1 to 10?

Answer:

Begin = int(input("Enter number"))
End = int(input("Enter end number"))

for i in range(Begin, End):
    if int(i%2) == 1: 
        print(i)

TADAH!!!

Say that we now want all prime numbers within this range:

Begin = int(input("Enter number"))
End = int(input("Enter end number"))

``for i in range(Begin, End):``

``for i > 1: 
       for n in range(2, End): 
           if (val % n) == 0: 
               break``
      `` else: 
           ``print(val)``

**Another fun example (with MadLibs)**

``Print(“Roses are red”)
Print(“Violets are blue”)
Print(“I love tapioca pudding”)
Print(“I may or may not be in my late eighties”)``

Say that we want to switch things up a bit:
Adjective = input(“Enter a colour”)
Flower_name = input(“Enter a flower name”)
Noun = input(“Enter a noun”)
Age = input(“Enter a life decade range”)

Print(“Roses are ” + Adjective)
Print(Flower_name + “are blue”)
Print(“I love” + Noun)
Print(“I may or may not be in my late” + Age)

Lists: Structures to store large series of information. 
A lot of times, working with large amounts of data. Need to manage and organize well. 
Generally, create a list and then use it thoruhgtout the program. 

Creat ae a list much like a variable. 

i.e. friends = [“Tom”, “Bill”, “Will”] 

Can then access individual items in this. Can use strings, numbers or Boolians. To see, can do: 
Print(friends). Can also access via index. Remember: THE INDEX STARTS AT 0. 

To access one element in an index, write:
Print(friends[Bill]) or Print(friends[1])

Note: If you use negatives, it indexes at the end of the list. i.e. print(friends[-1]) = from the back of the list. Position -1 is the first position from the end of the list. 
 COOL FUNCTION. To specify everything beyond a certain point, use the term:

Print(friends[1:]). That accesses everything PAST position 1 (including 1) in the list. i.e. Bill and Will. 

To select a range, place another value after the colon. 

Say that you wish to change a value however. i.e. Bill to Phil. 

friends = [“Tom”, “Bill”, “Will”] 
friends[1] = Julia
print(friends[1])
This would now function with Julia instead of Bill. 

Pt 2: lists in Python using functions!

When working with values, lists can be incredibly useful. Hence, a serie sof functions exists for them. So, say we have a list. 

friends = [“Venkmann”, “Stantz”, “Zedemore”, “Spengler”]
lucky_numbers = [2, 4, 6, 8]

One cool function is called the extend function. It’s used to append two lists together. 

i.e. friends.append(lucky_numbers)
print(friends)

Similarly, we can add details onto a list. 

i..e. friends.append(“Louis Tully”)
print(friends)

To add something into the middle of the list, use the function insert:
Friends.insert(1, “John”)
Print(friends)

To remove: use friends.remove(“Venkman”)
Print(friends)

We can also remove all the elements from a list. Use: friends.clear(), then print (friends). 

Another function: friends.pop()
Removes the last element from the list.

To see if something is in a list: friends.index(“Venkman”). Tells you it’s there. 

Can also count the number of occurances a number is in a list:
Print(Friends.count(“INSERT NAME”))

Can also sort the list in alphabetical (strings) or ascending number(num) order:
Print(friends.sort())

Can also copy a function by defining another function:

i.e. friends_2 = friends.copy()

Tuples: Data structure. Container to store multiple pieces of info. Similar to lsts, but with a few differnces. 

i.e. coordinates = (4, 5). Tupels cannot be changed or modified. 

Print(coordinates[0]) = 4. 

BUT CANNOT CHANGE THE ELEMENTS. 

Differences between tuples and lists = one is immutable, one is not. Lists are used more often, but tuples can exist. 

i.e. coordinates = [(4, 5), (6,7), (8,9)] = this is a group of tuples. 

FUNCTIONS

Collection of code to perform a task = definition. 
Helps to organize code more easily. 

Say that we wish to have a function that says hello to the user. 

i.e. def (the key statement). 

def say_hi(): 
	MUST TO INDENTED!
	i.e. print(“Hello world”)

For the function to work, we need to call it. When one writes “sayhi”, the program functions!

Can add more information to the function; we do this by adding parameters. 

Say that we want the function to know who to say hello to.

To do this:

def say_hi(“name”): 
	i.e. print(“Hello” + name)

We can even use more parameters:
def say_hi(“name”, “age”): 
	i.e. print(“Hello” + name + “, you don’t look a day over” + str(age) + “years old”)

*Note: Whenever one needs to add more details, be sure to create more functions. 

NEXT = The return statement: recall that python functions are a collection of code used for a particular task.  To perform the task, we can call a function. Usually, we just call it. But sometimes we want information ack from the function; hence, we want not only an execution of the task, but also a communication of what occurred. This is what return does; it returns information from a function. 

Say we want to cube a number. 

To create a function to cube a number, we would write:

Def cube(num): 
	num*num*num

cube(3)
If we run it, nothing HAPPENS! In fact, the cube function doesn’t do anything tey. It doesn’t work even if you write out the function. 

To get around this, we need to add a statement:

Def cube(num): 
	Return num*num*num

Print(cube(3))

Now it works! Can do this with any number. This is the basic idea of the return statement – it’s used to return a value to the caller. 

Now say that we set a result = cube(4). This stores the value that is returned. 
Hence, return statement can be useful for getting information from a function. 

Hence, the print(cube(4))) has 4 as a parameter; the return function gives us the value of this function. 

Note: CANNOT PUT CODE AFTER THE RETURN STATEMENT. The function ends there. 

IF STATEMENTS

Useful to execute a code when certain conditions are true and to execute another statement when those conditions do not hold. Helps to respond to data. If statements are used throughout everyday life; they are conditional situations. 

Say for instance we have the following case:

I am at a restaurant.
If I want to eat meat
	I order steak
Otherwise, I order a salad. 

This is an if statement, but also provides another situation if the condition is not met. We can even have a more complicated situation by adding other conditions. 

I am at a restaurant.
If I want to eat meat
	I order steak
Otherwise, if I want pasta
	I order penne alfredo
Otherwise
I order a salad. 
The idea is that if certain conditions are met (TRUE), an individual will do certain things; if other conditions are met, an individual will do other things. 

In Python, if statements can be defined by Boolian variables. 

i.e. is_male = True

if is_male:
	print(“You are male”)

But! If you change is_male = False, then nothing is printed. 

Say that there’s another situation. Well, one can develop a code that works along the lines of this: 

i.e. is_male = True

if is_male:
	print(“You are male”)
else:
	print(“You are not a male”)

TADAH! Note: you can make these situations quite complex. 

Say we add another variable. i.e. is_tall = True
Here, we learn about the almighty difference between AND and OR. Or = only one of the criteria is met. AND = BOTH criteria are met. 

For instance:

is_male = True
is_tall = True

if is_male or is_tall:
	print(“You are male or tall or both”)
else:
	print(“You are neither a male not tall”)

As you adjust the variables (Boolians) above, we can get different responses. 

But say that we want to add in more condiditons. What would one do?

is_male = True
is_tall = True

if is_male or is_tall:
	print(“You are male or tall or both”)
elif (stands for else if) is_male and not(is_tall):
	print(“You are a short male”)
elift is not(is_male) and is_tall:
print(“You are a tall non-male”)
else:
	print(“You are neither a male not tall”)

This now covers all situations! And you can now have fun adjusting the two conditions avbive to obtain different responses. 

These are for simple Boolians, but we can also do this using something known as comparison operators. This is useful to compare numbers or strings. 

Say we wish to create a function that takes the parameters we gave to determine what the largest number is. 

Def max_num (num_1, num_2, num_3): 
	If num_1 >= num_1 and num_1 >= num_3:
		return (num_1)
	elif num_2 >= num_1 and num_2 >= num_3:
return (num_2)
	else:
		return(num_3)
print(max_num(3, 4, 5))

This would give us 5 as a response. These comparisons are useful for if statemetns in numbers. But can also work for strings or Boolians. 

Notice the term >= is a comparison operator, used to define our comparison. 

Other operators: 

== means equivalent
!= means not equal
> Means greater than
< less than
>= greater than or equal to
<= less than or equal to

These are extremely useful!

 New example: How to build a more complicated calculator

Say we want to create a calculator that can add, multiply, divide and subtract. 

num1 = input(“Enter first number”)

Whatever the user enters, we want to convert it into a number. Usually, this is a string. Hence, we want it to be a number. 

So: we want to convert this into a number, with an operator. 

num1 = float(input(“Enter first number: ”))
op = input(“Enter operator: ”))
num1 = float(input(“Enter second number: ”))

Need to now figure out the operator.

If op == “+”:
	Print(num1 + num2)
elif op == “-”:
	Print(num1 - num2)
elif op == “/”:
	Print(num1 / num2)
elif op == “*”:
	Print(num1 * num2)
else:
	print(“Invalid operator”)

Then run! There you have it, a mini-calculator. 

Dictionaries in Python: these are special storage places where one can store key-value pairs. One can then refer to information by its key. 

Say that we want to convert a three digit month name into a full month name. 

monthConversion = {
“Jan”: “Janurary”, 
“Feb”: “February”,
“Mar”: “March”,
“Apr”: “April”,
“May”: “May”, 
“Jun”: “June”,
“Jul”: “July”,
“Aug”: “August”,
“Sep”: “September”,
“Oct”: “October”,
“Nov”: “November”,
“Dec”: “December”,
}

These are each keys with values. Now, can access via:
Print(monthConversion([“Nov”]))

Or: print(monthConversion.get(“Dec”))

    * •	Keys can also be NUMBERS! Just use numbers instead of strings for the key.

WHILE Loops: This is a loop that repeats itself and allows one to repeat a code multiple times. 

Can specify a few lines of code until a situation is false. The basic example is as follows:

i = 1
while i <= 10:
	print(i)
i +=1 (means add 1 to i)
print(“done with loop”)

So, while loops therefore are loops that repeat themselves until the condition is fully matched (namely, until the condition is not true); the condition is examined and performed until the value of i = 10.  

Say we want to create a guessing game. We have a secret word that the user wants to interact with until he/she can guess the word. We want the user to guess the word until they get it right. 

Secret_word = “cat”
Guess = “”
Guess_count = 0
Guess_limit = 3
Out_of_guesses = False

While Guess != Secret_word and not(out_of_guesses):
	If Guess_count < Guess_limit:
		Guess = input(“Enter guess: “)
		Guess_count +=1
	Else: 
		Out_of_guesses = True
If out_of_guesses:
	Print(“Sorry, that’s not correct. Game over”)
Else:
Print(“You win!”)

Say that we want to set a limit to the number of trials. To do so, we want to count the number of times the user has guessed. 

And there you have it, a fun way to integrate all that we’ve just learned about while loops, with variables and if statements!
Notice however the logic of the game, you have your information (the variables) from which you create a statement that will be looped (the game). But we use if /else statements to limit both the number of trials and the outcome message that the participant obtains. 

FOR loops: These are special types of loops. Allows us to loop over different collection in Python for discrete variables (i.e. letters or series of numbers). 

i.e. 
for variable in “longer word”:
	print(variable)

*This gives a different letter on each trial.

Another version of a for loop using an array:

friends = [“Monica”, “Phoebe”, “Rachel”]
For friend in friends:
	print(friend)

This loops through each value in the array. 

Can also loop through a series of numbers. 

i.e. for index in range(10):
	print(index)

OR 

for index in range(3, 10):
	print(index)
Ranges are also helpful for arrays:

friends = [“Monica”, “Phoebe”, “Rachel”]
For index in range(len(friends)):
	print(friends[index])

This provides a range for all the values in the array. 

For loops can also loop through strings. 

Say we have a range up to 5:

for index in range(5):
	if index == 0:
		print(“first iteration”)
	else:
		print(“Not the first iteration”)

The exponent function

Takes a number and raises it to a power. 

Normally in Python, we could simply write:

Print(x**y). This is xy. 

But there’s aother way that one could calculate exponents. AND it uses a for loop. 

Def raise_to_power (base_num, exp_num): 
	result (this is a variable) = 1
	for index in range(exp_num):
		result = result * base_num
return result
print( raise_to_power (base_num, exp_num))

And there you have it! 

*NOTE: You’re repeating the same equation exp_number of times; the information however is looped in the result variable.

Next: Nested Loops 

Here we go! Two new concepts: 

2D lists:

Say that we want to have a list: 

Num_grid = [ 
	1, 2, 3, 4
]

But another thing that can be done is to make all the elements inside the list a list!

i.e. num_grid = [
     [1, 2, 3], 
     [4, 5, 6], 
     [7, 8, 9], 
     [0]
]

This has four rows and three columsn. Say that you want to access one of the arrays.

Print(num_grid[0][0]) = 1 (in this case)

This gives the information for a [row][column]

But we can even take this idea a bit further, by creating a nested for loop (a for loop inside of a for loop). This can be used to print out all the elements inside of this array. 

For row in num_grid:
	Print (row)

Gives each row. BUT! To give each piece, we need another piece of information. 


For row in num_grid:
	For col in row:
		Print (col)

This prints out each element in an array. This is how you use a 2D list. 

TRANSLATOR example. 

Say that we want to devise a translator that converts all vowels into the letter g. 
i.e. hi => hg
How do we do this? Well, let’s first create a translator function. 

Def translate (phrase):
translation = “”:
for letter in phrase:
		if letter in “AEIOUaeiou”:
			translation = translation + “g”
		else:
			translation = translation + letter
	return translation

print(translate(input(“Enter a phrase: ”)))

And that’s how the for loop can be combined with an if statement. To keep the code simpler, we can also write:

Def translate (phrase):
translation = “”:
for letter in phrase:
		if letter.lower in “aeiou”:
			if letter.isupper: 
translation = translation + “G”
			else:
translation = translation + “g”
		else:
			translation = translation + letter
	return translation

print(translate(input(“Enter a phrase: ”)))

Next: How to make comments:

Print(“Comments are fun”)

Say that you just want to have a file for yourself. To do so, place a #.

i.e. # This is just a side note or THIS IS WHAT THE CODE DOES
To make a comment on multiple lines, just create another comment with a little hashtag. 

Comments can also be done with ‘’’. But officially, use #. Comments can also be helpful for understanding line code. Used to make sure that some codes are removed from the code. 

How to catch errors in Python

i.e. number = int(input(“Enter a number: “))
print(number)s

Say someone only mentions a written case. To handle this, use a try accept block. 

Say if someone entered a string, we can use: 

Try:  

number = int(input(“Enter a number: “))
print(number)s

except:
	print(“Invalid input”)

Therefore, this handles the error! We can accept certain errors. i.e. Can specify the type of error. 

i.e. 

number = int(input(“Enter a number: “))
print(number)s

except ZeroDivisionError:
print(“Divided by zero”)
except ValueError:
	print(“Invalid input”)

This can specify what the problem is. Interestingly, you can store the error as a variable. 

i.e. except ZeroDivisionError as err:
prin(err). It will state division by zero. 

Note that the more specific one is about the type of error, the better it is; it facilitates understanding of what occurred. 

Now: Reading from external files in Python. 

Individua;soften want to read files outside of their Python files (i.e. text files, html)

To do so, use the Python read command. 

i.e. Say that you want to read a file in Python. 

Open(“NAME OF FILE”, mode of file). 
Name of file.close()
*Name of the file is written if the file in the same directory of the Python file one is using otherwise type the relative path, or the absolute path.

Whenever you open a file, you need to close it as well. Hence, generally, it’s a good idea that whenever you open up a file, you want to make sure that you close it at some point. 

Mode include: “r” = read
“w” = write
“a” = append
“r+” = read and write

This open function will open the file. But generally, it’s easier to use this open function if you save it as a variable.

To find out what’s in the file, we can first:

    * 1)	Check that the file is readable:

employee_file = open(“employees.txt”, “r”). 
Print(employee_file.readable())

This will give a True or False statement as to the file’s readability. Note that this statement would be False if we were given permission to write in it. 

    * 2)	To read all the information on the file, type: 

employee_file = open(“employees.txt”, “r”). 
Print(employee_file.read())

    * 3)	To read one line, write: 

employee_file = open(“employees.txt”, “r”). 
Print(employee_file.readline())
employee_file.close()

*To read several lines write: file.readlines()
This function takes all the lines and places it in a list. One can then access each line via their number in the list. 

i.e. employee_file = open(“employees.txt”, “r”). 
Print(employee_file.readlines()[0]) 
employee_file.close()

In this case, this shows the first item in the list. 

One can also use the readlines function with a for loop. 

i.e. 
employee_file = open(“employees.txt”, “r”).
for employee in employee_file.readlines():
	Print(employee)
employee_file.close()

This is another way to read all employees in the file. 

Writing and appending to files in Python

employee_file = open(“employees.txt”, “r”). 
Print(employee_file.read())
employee_file.close()

Say that now we want to add some text onto the file. 

To do this: 

employee_file = open(“employees.txt”, “a”). 
Print(employee_file.write(“Tom - HR”))
employee_file.close()

This adds this information to the original file. Must be careful; if you append twice, it adds the details to the same line twice. To add a new line, remember to place:  (“\nTom – HR”)

BUT! If you change the mode: 

employee_file = open(“employees.txt”, “w”). 
Print(employee_file.write(“Tom - HR”))
employee_file.close()

The only bit of information that will be there is Tom – HR. NOTHING ELSE. 

W can also create a new file. How? Change the extension or name of the file!

i.e. employee_file = open(“employees1.txt”, “w”). 
Print(employee_file.write(“Tom - HR”))
employee_file.close()

To make the file html: 
i.e. employee_file = open(“employees1.html”, “w”). 
Print(employee_file.write(“<p> This is HTML </p>”))
employee_file.close()

Modules:

Modules are a Python file we can import into another file in Python. 

How do we do this you ask? Go to the top of a new Jupyter notebook file and write: 

Import NAME OF FILE

Can then use all the files in that. 

i.e. 

print(useful_tools.roll_dice(#))

Hence, importing files from other files saves time from copying and pasting over and over again. 

Place to find a mega list of modules = Python Module Index. These are modules inside of Python that one can already access. 

Using modules can seriously save time. There’s a lot of files. The question is: where are all these modules stored? Some are stored within (built-in). While others are NOT built in but they are in external libraries.  

In addition looking at these standard modules, there are many other modules that are installed beyond Python. To do so, find a source online! Part of the fun with computer languages is looking for new formats. 

i.e. pip. Pip is used as a package manager to install different Python modules. 

First: make sure that Pip is installed; go onto your terminal (konsole) and write: 
Pip – version

If not, install Pip! Most legitimate Python modules use Pip. 

Say that we find Python Docs, which we like. To download, write:

Pip install python-docx. 
THEN PRESS ENTER. Tadah! The new download should now be in site-packages in the external library. In this case, the file is under “docs”. 
To import, write: 

Import docx

And now, you can use it! To remove, can also use Pip. 

Go back to the terminal and type:

Pip unistall python.docx

While there are tons of these modules, the quest is now to find which ones are most useful. 

Classes and Objects in Python

Not all data can be stored as Strings, numbers of boolians. But we can create our own datatypes. 

How? Make a new class. Say that you want to represent a student in Python. Can create a class for a student. 

Do so via typing, and then using an initialized function:

class Student:
	 def __init__(self, name, major, GPA, is_on_vacation): 
		self.name = name
		self. major = major
self. GPA = GPA
		self. is_on_vacation = is_on_vacation

This is just a template, however.  
To then create an example, we create an object on a new page, and write:

From Student (file name) import Student (the class)

Student1 = student(“Tony”, “Arts”, 3.8, False)
print(student1.name OR GPA OR major OR is_on_vacation)
 What’s cool about this, is that you can create a class to model a real datatype. 





Fun example: Building a MCQ Quiz

This involves classes, if statements and loops all together. 

Here we have our basics:

Question_prompts = [
	“What colour is the sky?\n(a)Green\n(b) Violet\n(c)Red\n(d)Blue\n\n”,
	“What colour is a banana?\n(a)Grey\n(b) Yellow\n(c)Red\n(d)Blue\n\n”,
	“What colour is a red car?\n(a)Green\n(b) Yellow\n(c)Red\n(d)Blue\n\n”
]

There are two parts however: The question and the answer. To store the question and the answer, we need to create a class. On another page write: 

class Question:
	def__init__(self, prompt, answer):
		self.prompt = prompt
		self.answer = answer

Then, on the main Python file, write:

From Question import Question

Then, one can write: 

Question = [
	Question(question_prompts[0], “d”),
	Question(question_prompts[1], “b”),
	Question(question_prompts[2], “c”),
]

Def  run_test(questions) :
	Score = 0
	for question in questions:
answer = input(question.prompt). 
if answer == question.answer:
		score +=1
print(“You got “ + str(score) + “/” + str(len(questions) + “correct”)

run_test(questions)

Then click enter
So, this helps to create a full MCQ test.

Class Functions in Python

These are used to adjust our classes using specific designated functions. 

Saved on a student file:

Class Student:
def __init__(self, name, major, GPA): 
		self.name = name
		self. major = major
self. GPA = GPA

A class function would be: 

def on_honor(self): 
	if self.GPA >=3.5:
		return True
	else: 
		return False

On another file, write: 

From student import Student

student1 = Student(“Brian”, “Arts”, 3.4)
student2 = Student(“Julie”, “Science”, 3.9)

print(student1.on_honour()) – gives a result as True or False. This is just a very basic breakdown of how to use class functions. Helps the user to think about how they can modify values within an object. 

Inheritance:

Inheritance is where we can define a bunch of attributes/functions inside a class and create another class that can inherit these same attributes. 

i.e. 

class Swedish_Chef:

def make_chicken(self):
	print(“The chef has made a chicken! HUHUHUHU”)

def make_salad(self):
	print(“The chef has thrown some salad at you”)

def make_special_dish(self):
	print(“The chef has made a special dish…Buyer beware…”)

On a new file: 

From Chef import Swedish_Chef

myChef = Swedish_Chef()

myChef.make_chicken() 

Say that now you want to model a different chef. If a new Chef could do the same as our regular chef and has different (better) dishes. 

We could either redo the same steps via copy and paste OR can use inheritance. 

To do so, write:

From Chef import Swedish_Chef

Class BetterChef(Chef): 
	Def make_newfood(self)” 
		Print(“The chef makes you a wonderful dish that both reminds you of the flavours of your youth and the gentle aroma of the meals tasted on a Grand Tour of Europe”

This then allows the following to work just as it did before!

myNewChef = BetterChef()

myNewChef.make_newfood()

NOTE: Because the class is inheriting the values/statements of another class, if you want to override it, this must be done on the file of the new chef. Doing so allows the new data to override the previous statement. 

**Chapter 3: Ok...I'm starting to get the hang of this...what do I do now?**

We're glad to hear that you're still with us; the party is now just getting started.
 
The point of any computer language (in practice) has less to do with knowing every single tiny detail about how the overall language works (that is, unless one is REALLY interested about it), but more about using your knowledge and critical thinking to examine the logic of the code and use it to explore different questions. With your newfound knowledge of Jupiter notebook and Python, you may feel like you're ready to overcome any challenge...but the truth is, challenges will always be there.

But, **DON'T PANIC**! We're here for you!

When facing a difficult problem, it is often useful to start asking yourself questions in a retroactive way, such as: "If I ultimately want to get to _this_ final step, and given the information that I _already_ have, what steps would I _gradually need to take_ to get from _the final question back to my start point_?". 

While seemingly counterintuitive, this retroactive thinking procedure often helps to clarify the logical flow of the question at hand, which in turn, might just help with data analysis by providing insight into the steps that are necessary in order to answer that question (it also may serve you well in your attempt to maintain any remaining sanity!). 

Then, think to yourself: "What codes/functions/steps can I use to get from point A in this logical procedure to point B?". Here, either refer to reference notes (such as the ones found in this document) or on online resources. If all else seems confusing, don't feel shy to ask an expert for help; _but remember the Golden Rule_:
"Ask Grad Students/Francis first. Ask Dr. Steele after". 

Below are some web sources (and a few actual human Concordia resources) that might be useful in your quest to explore the awesomeness that is the human brain:

1) A great source for introduction to Python (with video): https://www.mikedane.com/programming-languages/python/in-one-video/
2) An awesome reference to using Python (and for techniques in debugging): https://swcarpentry.github.io/python-novice-inflammation/
3) Useful website link for Linux (Konsole) commands: https://www.ubuntupit.com/the-50-best-linux-commands-to-run-in-the-terminal/
4) NumPy Reference is a guide to a commonly used module in the Neural ABC lab. Especially useful for examining arrays and matrices (lots and lots of matrices...): at https://numpy.org/doc/1.17/reference/index.html
5) Very useful site for different Python packages (i.e. NumPy for numerical computations and matrices, Pandas for table/spreadsheet management, matplotlib for plotting, nibabel for neuroimaging data, etc): https://www.scipy.org/docs.html - Hence, this is a very useful site for different Python packages, which can be installed in an anaconda environment 
6) Reference to the Human Connectome Project's Workbench (useful for mapping purposes): https://www.humanconnectome.org/software/connectome-workbench
7) Reference to the creators of Python themselves for information regarding the newest edition of Python: https://docs.python.org/3/whatsnew/3.8.html
8) Data Scientifique is a workshop resource, headed by Yara Abu Awad, directed towards graduate-level individuals who are interesting in learning how to improve their coding skills: www.datascientifique.ca
9) A "fun" resource for coding information: https://www.geeksforgeeks.org/python-programming-language/ and https://www.geeksforgeeks.org/python-random-sample-function/ (for random samples)

We hope that they will serve you well and we wish you the very best of luck on your journey!
