# Notes 9 Submission

## The ```grep``` Command

**Definition:**
The ```grep``` command is similiar to the ```cat``` command, in that it reads the content of a file and displays it for the user. The difference being that grep is much more flexible in how it does this and what a user can do. With ```grep``` you can give it specific instructions to:
* Look for specific words
* Single out specific patterns
* Recognize columns and delimiters.

**Formula/Usage:**

```bash
grep [option] [pattern to search for] [path/to/desired/file]
```
**Example:**

<img src="grep.png" alt="grep example" width="600">

## The ```awk``` Command

**Definition:**
Like the ```grep``` command, the ```awk``` command is used to search a files contents for patterns or symbols, and display it in terminal. However ```awk``` also allows for a multitude of ways to manipulate, format, and present the data, like a more powerful version of ```cut```.

**Formula/Usage:**

```bash
awk [option] '{action to perform}' [path/to/desired/file]
```

**Example:**

<img src="awk.png" alt="awk example" width="600">

## The ```sed``` Command

**Definition:**
The ```sed``` command is a command to modify or replace text displayed from a file. It allows you to select patterns or words directly and display them as the user specifies. These commands will not modify the original file by default, but can be specified to do so.

**Formula/Usage:**

```bash
sed [option] '{action to be performed}' [path/to/desired/file]
```

**Example:**

<img src="sed.png" alt="sed example" width="600">

## The Pipe: ```|```

**Explanation of Usage:**
The pipe, ```|```, is a simple but very useful function. It allows you to execute a command, and then pass that output to another command to perform additional actions. By chaining commands together a user can essentially perform complex tasks in a single line of the terminal.

**Examples:**

*In the below example, ```grep``` passes all lines to ```wc``` to get a line count*
<img src="pipe1.png" alt="pipe example 1" width="600">

*In the below example, ```grep``` finds all FAIL attempts, passes it to ```awk``` which lists out all the usernames for FAIL attempts.*

<img src="pipe2.png" alt="pipe example 2" width="600">

*In the below example, ```tail``` takes the last 10 lines, passes them to ```grep```, which pulls the SUCCESS attempts and passes it to ```awk``` which pulls just the date, user, action, and attempt status*
<img src="pipe3.png" alt="pipe example 3" width="600">

## Save Output to File: ```>```

**Explanation of Usage:**
The function ```>``` is useful in that rather then just displaying the outputs of a command, you can save them to a file for later analysis/use. This is particularly useful in creating logs or storing results.

**Examples:**

*In the below example, the ```grep``` output isolating all lines with DENIED attempts is saved to a new log called accessDENIED.log*
<img src="saveto1.png" alt="save to example 1" width="600">


*In the below example, ```grep``` isolates the SUCCESS attempts, passes it to ```awk``` which prints the specified fields and then saves to a file named successlogin.log*
<img src="saveto2.png" alt="save to example 2" width="600">


*In the below example, ```tail``` takes the last 10 lines and passes them to ```awk``` to be reordered and saved to a file named recentaccess.log*
<img src="saveto3.png" alt="save to example 3" width="600">

