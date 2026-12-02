# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"

<img width="960" height="877" alt="Screenshot 2026-12-02 105708" src="https://github.com/user-attachments/assets/7dde4791-9c4a-41d4-b931-d1d00d89e6c1" />



## COMMAND AND OUTPUT

Remove the directory "my-folder"

## COMMAND AND OUTPUT


<img width="935" height="357" alt="Screenshot 2026-12-02 122457" src="https://github.com/user-attachments/assets/17c4ffad-7e64-45e0-9a37-f14663d9d206" />


Create the file Rose.txt

<img width="940" height="282" alt="Screenshot 2026-12-02 110104" src="https://github.com/user-attachments/assets/cc109f51-4dfa-4b4c-99fc-6872c90fc9cc" />



## COMMAND AND OUTPUT


Create the file hello.txt using echo and redirection

<img width="957" height="380" alt="Screenshot 2026-12-02 105913" src="https://github.com/user-attachments/assets/030aee9d-5a02-45ab-b9e9-5c4da601755a" />







Copy the file hello.txt into the file hello1.txt

## COMMAND AND OUTPUT



<img width="950" height="226" alt="Screenshot 2026-12-02 110017" src="https://github.com/user-attachments/assets/c68998e2-bfea-44d6-8698-c7d2bb85869c" />



Remove the file hello1.txt

## COMMAND AND OUTPUT

<img width="940" height="282" alt="Screenshot 2026-12-02 110104" src="https://github.com/user-attachments/assets/1276f45d-a9e7-4e08-a87b-5fd08263192e" />



List out the file hello1.txt in the current directory

## COMMAND AND OUTPUT



<img width="946" height="912" alt="Screenshot 2026-12-02 122631" src="https://github.com/user-attachments/assets/9d349fbf-3eee-4ad3-ba8f-644f8a5eb59d" />



List out all the associated file extensions 

## COMMAND AND OUTPUT


<img width="943" height="947" alt="Screenshot 2026-12-02 110136" src="https://github.com/user-attachments/assets/5ec16a38-937e-41b0-bd89-4b8560fbbd3d" />


Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT


<img width="942" height="223" alt="Screenshot 2026-12-02 110306" src="https://github.com/user-attachments/assets/cea7a4e6-08c1-43b8-8310-290637f30a12" />



## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".





## OUTPUT


<img width="672" height="162" alt="507397133-bf6f17e0-e07e-4942-bad8-0648fdd54ae2" src="https://github.com/user-attachments/assets/67532cf4-2112-4b52-bd36-445114b326df" />



Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.



## OUTPUT


<img width="583" height="165" alt="507397171-d1cd5844-0d94-4761-9a90-727ae05d1b34" src="https://github.com/user-attachments/assets/80d1d607-dc88-4f6e-a026-2e3cd9568dcd" />



Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.




## OUTPUT



<img width="627" height="208" alt="507397250-05ef6178-55e1-4a50-bc19-536271ee4ef9" src="https://github.com/user-attachments/assets/0b97e5a6-70d3-45df-a9da-33fc9f0e24ed" />



Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## OUTPUT


<img width="827" height="247" alt="507397355-f43d5a99-dbc9-4949-a6a4-e119a9eadbc3" src="https://github.com/user-attachments/assets/7079072e-e0f4-4d80-bf06-21377560e17c" />




Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.


## OUTPUT


<img width="662" height="412" alt="507397387-0d76467f-4e98-4c6b-be41-ea7bc647767e" src="https://github.com/user-attachments/assets/00da93b5-3b0d-4f73-b36a-9a353a327651" />



# RESULT:
The commands/batch files are executed successfully.

