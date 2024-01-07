`#! /usr/bin/env bash `								--- The pathname to the program to run to interpret the script. Scripts do not need to end in .sh  
`chmod +x mybashfile`							--- change file properties to make it executable  
`bash`											--- Starts a new bash shell.   
`exit`											--- close current bash shell process  
`PATH=$PATH:$HOME/mybin`						--- Add a new directory for PATH to look for user specific programs, separated by :  


****** **REDIRECTION** ******  
Used to send streams to and from files  
`cat /etc/file 1> output.txt 2> error.txt` 			--- Redirection of stdout '1>' and stderr '2>'  
`cat /etc/file &> output.txt`							--- Redirecting both stdout and stderr to the same file  
`cat < file.txt	`									--- Input redirection stdin  
`file.txt << endText` 								--- Allows us to input text up to a specific input string 'endText' in this case  
`command1 |& command2`							--- pipe stdrr and stdout outputs to command2  
`command & >> file`								--- append stderr and stdout output to file  


Bash commands can be built in to the shell or can be run as a command originating from outside the shell
The command verion may have more functionality and therefore may want to be called instead. By defaul it will run the builtin version.

To run the command version:  
`command echo hello`  
`builtin echo hello`  

To disable or reenable the builtin version of echo  
`enable -n echo`  
`enable echo`  

`help`											--- displays the list of builtin shell commands  
To see where the command is being called from   
`command -V echo`


****** **BRACE EXPANSION** ******  
Braces behave like a for loop. It will run a command, iterating though a sequence within  
`# echo {1..4} = 1 2 3 4`  
`# echo {cat,dog,fox} = cat dog fox`  
`# echo {a..z..2}	`						--- iterates every 2nd letter  
`# touch file_{1..c}{a..c}`						--- Similar to a nested for loop  


******** **PARAMATER EXPANSION** ********  
Recalls stored values and transform them in various ways  
**`# greeting="Hello There!"`**  
**`# echo $greeting = Hello There!`**  
**`# echo ${greeting} = Hello There!`**				--- Except this allows us to perform operations on the string
**`# echo ${greeting:6} = There!`**				--- Start at the 6th element
**`# echo ${greeting/There/All} = Hello All!`**			--- Word substitution


****** **COMMAND SUBSTITUTION** ******  
Used to capture the output of one command to be used in another command  
**`# output.txt < "The kernal is $(uname -r)"`**  
**`# output.txt < "The kernal is `uname -r`"`**			--- `cmd` is the same as $(cmd)  
**`# echo "Printing from Python: $(python3 -c 'print("Hello World!")')"`**   


****** **ARITHMETIC EXPANSION** ******  
Perform mathematical operations on integers  
`# echo $(( 2 + 2 )) = 4`  


****** **ARITHMETIC EVALUATION** ******  
Performs a mathematical operation on a variable but does not print to display
# a=10; (( a+=3 ))									--- The variable does not require a $
# echo $a = 13
# let a+=3											--- Similarly using the let command will perform the same arithmetic


****** `ECHO` ****** 
`**echo 'version $(uname -r)'**` 					--- Interprets everything within the quotes as literal  
`**echo "version $(uname -r)"**`							--- Will execute the commands within the quotes  
`**echo -e "\aError!\nSomething\t bad"**`					--- Interprets escape charaters  
`**echo -n "Hello!"**`									--- Removes the automatic newline at the end of the output
`**printf "Hello %d %s" $number $name**`					--- printf allows for more complex print functionality 


****** **VARIABLES** ******  
# env												--- Displays all environment variables
# declare -flag myvar								--- Declare sets conditions on variables such as upper -u, lower -l, or immutable -r 
# export myvar="123abc"	| declare -x myvar			--- Variables can be made available outside of the shell script by exporting them
# a=1; (a=2); echo $a = 1							--- When declaring a variable within parenthesis (), a new process is started and when the parenthesis is closed, so is the reference to that variable.
# a=1; {a=2}; echo $a = 2							--- In contrast to variables declared within the body of a function using braces {}, its value is changed throught the shell
# source ./script.sh or # . ./script.sh				--- Source allows variables used in a script to be made available to the shell


****** TEST ****** 				
We can use the [] to perform a test on the file/value. Use "help test" for more information. 
# [ -d /bin/bash ]									--- Test to see if /bin/bash is a directory
# [ "cat" = "dog" ]
# echo $?											--- $? known as an exit status. By default returns 0 - true/success and 1 - false/fail


****** EXTENDED TEST ****** 
# [[ "cat" = "dog" && -a /bin/bash ]] 				--- More than one condition can be tested in a single test
# [[ "cat" =~ c.* ]]								--- "=~" tries to match the regular expression following it
# [[ ! -a $(which nmap) ]]							--- If the application 'nmap' does NOT exist on the system


****** ARRAYS ****** 
# snacks=("apple" "orange" "pear")					--- Creates an array
# echo ${snacks[2]}									--- Prints the nth element (Note it is placed inside a paramater expansion to perform list operation
# echo ${snacks[@]}									--- Prints all elements in the array
# snacks+=("mango")									--- Appends to the end of the array


****** IF ELSE ****** 
If else statements can use EXTENDED TEST or ARITHMETIC EXPANSION as a condition to test for true/false
if [[ $a > 4 ]]
if (( $a > 4 )) 
then
	echo $a is greater than 4
elif  
	
else
	echo $a is less than 4
fi


****** WHILE - loops will run while a condition is true
****** UNTIL - loops will execute while the condition is not true
while (( $a < 10 ))
until (( $a == 10 ))
do
	echo a: $a
	(( a++ ))
done


****** FOR statements can take different types of conditional expressions
for i in 1 2 3
for { 1..100 }										--- Brace expansion$
for (( i=1; i<=100; i ++ ))							--- Arithmetic evaluation
for i in ${fruits[@]}								---	Elements in array
for i in $(ls)										--- Command substitution. 
for i in $(<my_file)								--- Pipes elements of my_file separated by whitespace and newlines
do 
	echo $i 
done


****** CASE statements ****** 

case $animal in 
	cat) echo "Feline";;							--- Explicit conditions ends in ;;
	dog|puppy) echo "Canine";;						--- Use pipe as a or statement
	*) echo "Everything else"						--- * will catch all other conditions
esac


****** FUNCTIONS ****** 

myfunc(){
	local myvar="Hello"								--- Defining a local variable accessible only within the function
	typeset -i myvar=2								--- Similarly the typeset command will set a variable as local 
	echo $FUNCNAME									--- Special variable that passes the name of the function
	
	--- The following  variables can be used to reference arguments passed to bash scripts or functions
	echo $@											--- All arguments passed to the function
	echo $1											--- The first argument passed
	echo $#											---	Total number of variables passed as arguments
	exit <VAULE>									--- Does not need to be decalred. Can set an exit status value but is 0 by default if successful. $? can call the exit status outside the func
}

# myfunc $(ls /)									--- Calling a function and using command substitution as an argument
# export -f myfunc									--- Export the function and make it available the shell


****** READING from a FILE ****** 
while read f
do
	echo "Reading lines one by one: $f"
done < ~/file.txt

ls -l | while read a b c d							--- Read is used to pull apart the output of ls- l and assign to variables. $d is assigned all remaining elemets
do
	echo "Owner of file is: $c"
done



****** PASSING OPTIONS ****** 
Arguments to a script are actioned using a combination of while and case. getopts 
while getopts u:p: option							--- :u:p declares a -u and -p option must be passed as arguments
while getopts :u:p: option							--- The proceeding : before 'u:' states all other options that have not been defined
do
	case $option in
		u) user="$OPTARG";;
		p) pass="$OPTARG";;
		?) echo "Catching all other non-defined options"
	esac
done


****** INTERACTIVE INPUT ****** 
Use the 'read ' and 'select' command to prompt user for input
# read my_input										--- reads input and registers it as variable my_input
# read -p "What is your name? " my_input			--- Read command with a prompt

To give a user a choice of options, the 'select' command is used with options 
select animal in "cat" "dog" "bird" "quit"
do	
	case $animal in 
		cat) echo "Cat!"; break;;
		dog) echo "Dog!";;
		quit) break;;
		*) echo "Unknown"
done





SED
