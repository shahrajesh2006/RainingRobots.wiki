# Learn Python Programming

https://www.learnpython.org/en/Welcome (Please use this website)

https://www.w3schools.com/python/default.asp

# Online Editor
https://repl.it/languages/python3


# Programming Challenge 1:
In the below list var - write a program to find and print all the numbers greater than 5. Please use loop.

numbers=[1,7,3,6,9,20,5,6,8]

# Programming Challenge 2:
In the below list var - write a program to find and print all the cities which start with character "a". please use loop

cities=["richmond","new york", "chicago", "altanta","san francisco","austin","alexandria"]

# Bonus Challenge:
For the challenge 1: accept the input from user as below and print all the number greater than that number.

mynum= input("Enter a number between 1 and 20: ")

If user entered 10 then you will only print 20.

# Programming Challenge 3:

Guess a random number between 1-100
``
Write a program to accept the input from user. - "Please enter a number between 1-100"
If the user input is same as random number print "You Won!!"
If the user input is lower than random mumber print "You guessed low"
If the user input is higher than random number print "Youg guessed high"
Allow user to continue : print "You want to guess again? y/n"
if user enter "y" then continue program "Please enter a number between 1-100"
if user enter "n" then exit the program.
https://creately.com/diagram/example/hrwbhxhm2/Guess%20the%20Number%20Game


`import time`

`def challenge1():`
  `cities = ["Richmond","New York", "Chicago", "Atlanta", "Austin", "Alexandria"]`
  `for i in cities: `
    `x = i.startswith("A")`
    `if x == True: `
      `print (i) `

`def challenge2():`
  `numbers = [1,7,3,6,9,20,5,6,8,9,0] `
  `for number in numbers:`
    `if number > 5: `
      `print(number)`
`counter=0`
`while True :`
  `print("-----------")`
  `print(counter)`
  `print("-----------")`
  `challenge1()`
  `challenge2()`
  `counter=counter+1`
  `time.sleep(1)`
