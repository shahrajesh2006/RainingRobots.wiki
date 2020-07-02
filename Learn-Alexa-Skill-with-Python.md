[Programming Challenge 1:](#C1)

[Programming Challenge 2:](#C2)

[Programming Challenge 3:](#C3)

[Programming Challenge 4:](#C4)

[Programming Challenge 5:](#C5)

[Programming Challenge 6:](#C6)

[Programming Challenge 7:](#C7)

[Programming Challenge 8:](#C8)

-------
<a name="C1"/>

# Programming Challenge 1(due:06/18):
<pre>
Import the High Low Game from Alexa Skill Examples to get this working.
Change the invocation to "rr games"

Replace the the code lambda_function.py with code from here https://raw.githubusercontent.com/shahrajesh2006/RainingRobots/master/Rajesh/AlexaSkill/Challenge1/lambda_function.py

This code has two main handlers:
LaunchRequest
NumberGuessIntent

Play the game!

Make sure you understand code in both handlers line by line.

Save "lambda_function.py" your code under your folder name in github "AlexaSkills/Challenge1"
</pre>
<a name="C2"/>

# Programming Challenge 2(due 06/23) :

<pre>
Use the code you created in Challenge 1.
In this challenge we will introduce two new intents and write handler code for it.
AMAZON.YesIntent 
AMAZON.NoIntent 

After every time user guesses a number, prompt "Do want to continue yes or no"
If user says "yes" that will trigger AMAZON.YesIntent. This will prompt user -"Guess a number betwen 1 and 100"
If user says "no" that will trigger AMAZON.NoIntent. This will prompt user "Thanks for playing, Bye Bye" and end the session.

Bonus Challenge : Create a new variable "status" in the session, which will have two values "playing" and "waiting".
In the launch request set the value to "playing".  When user is guessing number check the value is "playing" before proceeding further. Flip the value to "waiting" before checking the guess number.  In the YesIntent flip the value to "playing". 
</pre>


<a name="C3"/>

# Programming Challenge 3(due 07/04) :
<pre>
Copy the code from Challenge 1 and Make it two player challenge. 
User the Player class created earlier in the python challenge.
Create the Player 1 and Player 2 object and save it in the session.
Create a new intent to capture player names.
Generate the Random number for each player.
Save the Player names in the Session.
Create a new variable "game_status" in the session, which will have values
1. waiting_for_player1_name
3. waiting_for_player2_name
2. player_one_playing
3. player_two_playing
4. results

In the launch request set the value to "playing".  When user is guessing number check the value is "playing" before proceeding further. Flip the value to "waiting" before checking the guess number.  In the YesIntent flip the value to "playing". 

Start the game after both player have said the name.
Save the score of each player in the session.
</pre>






--------
In the below list var - write a program to find and print all the numbers greater than 5. Please use loop.

numbers=[1,7,3,6,9,20,5,6,8]

<a name="C2A"/>

# Programming Challenge 2:
In the below list var - write a program to find and print all the cities which start with character "a". please use loop

cities=["richmond","new york", "chicago", "altanta","san francisco","austin","alexandria"]


# Bonus Challenge:
For the challenge 1: accept the input from user as below and print all the number greater than that number.

mynum= input("Enter a number between 1 and 20: ")

If user entered 10 then you will only print 20.

<a name="C3"/>

# Programming Challenge 3:

Guess a random number between 1-100
<pre>
Write a program to accept the input from user. - "Please enter a number between 1-100"
If the user input is same as random number print "You Won!!"
If the user input is lower than random mumber print "You guessed low"
If the user input is higher than random number print "Youg guessed high"
Allow user to continue : print "You want to guess again? y/n"
if user enter "y" then continue program "Please enter a number between 1-100"
if user enter "n" then exit the program.
https://creately.com/diagram/example/hrwbhxhm2/Guess%20the%20Number%20Game

</pre>

<a name="C4"/>

# Programming Challenge 4:(Due By 4/25)


Can I Guess Your Favorite Animal? (Rajesh Uncles Childhood Game :)
<pre>
1. We will start with list of 10 Strings of animal names. 
2. Please define list with following 10 animal names:
     1.Dog, 
     2.Cat, 
     3.Mouse, 
     4.Lion, 
     5.Tiger, 
     6.Monkey, 
     7.Snake, 
     8.Giraffe, 
     9.Elephant, 
     10.Cheetah

3. Then define four list with following categories
category 1: Dog, Tiger, Giraffe, Cheetah 
category 2: Cat, Monkey, Elephant, Cheetah 
category 3: Mouse, Snake, Giraffe, Elephant, Cheetah 
category 4: Lion, Tiger, Monkey, Snake, Giraffe, Elephant, Cheetah

4. Print the original list to the user with all ten animals 
5. Now ask the user to remember one of the 10 animals the list defined in step #2
7. First print each category for the user to see 
8. Ask the user if the animal is in category 1: (yes or no)
9. Repeat step #5 for the rest of the categories (2,3,4)
10. Add the numbers of the categories for which users answered "yes"
   example: if the user remembers "monkey", then he should should say "yes" for categories 2 and 4. So the answer will be 
   2 + 4 = 6 ("Monkey", which corresponds to the sixth animal in the original array)
11. Print "Your favorite animal is ___________" (based on the calculated value in #10)


**HINTS**
1. Define variables to capture the user inputs for each category
2. Add all the "yes" answers from the user to find the your favorite animal
3. For #11, you can reference and print the animal from the original list using LIST INDEX (ex. animals[1] = "Cat")
  **REMEMBER WHILE CODING THAT A LIST STARTS WITH 0, NOT WITH 1**

INCLUDE HONOR CODE:  “I have neither given nor received unauthorized assistance on this assignment.” (initials)
</pre>

<a name="C5"/>

# Programming Challenge 5:(Due By 4/25)
<pre>
Create Robot Class with functions as described in the below video-
Create a constructor function
Creatae two robot objects and call the function. 
https://www.youtube.com/watch?v=wfcWRAxRVBA
</pre>

<a name="C6"/>

# Programming Challenge 6: (Due By 5/2)

Guess a random number between 1-100 (Two Players)
<pre>
1. Create a new challenge, in which you will modify the code from challenge 3.
2. Now, we are creating a two player interactive game. 
3. Create a class called "Player", which has the following constructors and functions:
   a. Constructor with three arguments: "playerName", "randomNumber", and "numberOfAttempts"
   b. "incrementNumberOfAttempts(self)": a function which will increment the number attempts by 1
   c. "isGuessNumberValid(self, guessNumber)":Function which will compare the user's entered value and the random number 
       to return three values; high, low, and valid. 
4. When the program is ran, ask for the following inputs from the user: "Enter player 1 name: "
5. Create a new player object (for "player1"), with the three arguments which you defined in the constructor 
(ex. ("Rajesh", 4, 0)). (The player's name is captured from step 4) 
**Use the code Challenge 3 to generate a random number**
6. Ask for the following inputs from the user: "Enter player 2 name: "
7. Create a new player object (for "player2"), with the three arguments which you defined in the constructor 
(ex. ("Hansika", 8, 0)). (The player's name is captured from step 4) 
**Use the code Challenge 3 to generate a random number**
8. Print "player1.playerName" plays first.
9. Take a user input for "Guess a number between 1-100"
10. Call the function "isGuessNumberValid" on the "player1" object to find if the guess was high, low or valid. 
11. If the player's was not high, print "You guessed high", 
    if low, print "You guessed low", 
    if valid, print "You guessed RIGHT!"
    **Repeat this in a loop till the user answer is valid**
12. Keep a counter of the number of attempts by calling the function "incrementNumberOfAttempts" on the "player1" object
13. After player 1 successfully guesses right, print("Now" + player2.playerName + "plays!")
14. Now repeat steps 9-13 for "player2"
15. Compare the two player objects to see whose completed the game in the least amount of "numberOfAttempts"
16. At the end print the name of the winner, along with the number of attempts. Its possible to have a tie - in that case print "Its a tie"


</pre>

<a name="C7"/>

# Programming Challenge 7: (Due By 5/9)

<pre>
1. Use the code you created for Challenge 6 in this challenge
2. Move code for Player class to a new file "Player.py"
3. import the Player class in the main.py and run the program to make sure it works
4. Create a new function "playGame()" which will loop throug the player attempts - copy code from Challenge 6.
5. Now this the program will start by asking how many players want to play(max 10)? If user enters 5. Then program will prompt for each players name for e.g. "Player 1 enter name: "Player 2 enter name: etc.
6. There is limit of 10 players at a time.
7. Think of using loop to take user input for names based on number of players entered
8. Also you have to save the player objects in a list because you don't know how many players are going play.
This can be done by defining a list variable as below

print("Welcome to the random number game")

players =[] #create empty list of players when the program starts

# When you create player object you can add it to the list as shown below
#Lest assume 5 players want to play the games
count=0
while count < 5:
  playername= input("Player"+str(count+1)+ " what would you like your name to be:")
  NewPlayer = Player(playername, random.randrange(1,101), 0)
  players.append(NewPlayer)
  count=count+1

print("Following player are signed up...Now lets play the Game")

count=0
while count < 5:
  players[count].playGame()
  count=count+1 

9. Write a loop to find who has the lowest attempt and print the Winner.
10. In case of tie the winner will be the first player to play the game.
</pre>

# Programming Challenge 7 Bonus: (Due By 5/19)
User the python sort function to sort the players by the "attempts"
attempts from low to high


To Do this python has built-in "sort" function
players.sort(key=lambda x: x.attempts, reverse=False)

Click here to see the Sorting Diagram
https://drive.google.com/file/d/19CzoidIAVURYWBoAAgVRgfkd2dNzsrIT/view?usp=sharing

After the sort pick the first player as winner. If you have more players with same attempts(Which means its a Tie)
print all the name from lowest to highest attempts.
If you find a tie in the Challenge 7. For example 5 players have following score : 2, 2, 3,3,5 or 2,4,5,2,3 
Print all the Results for all the players and Print "Its a Tie - No clear winner!!"

<a name="C8"/>

# Programming Challenge 8 : (Due By 5/19)
<pre>
This challenge is using the program in Challenge 7.
Save the winner score in a file name "bestscore.txt as two lines
Winner of the the last game: "playername"
Best score of the last game:"attempts"

When the program starts  Print the following lines:
Winner of the the last game: <player name>
Best score of the last game:<attempts>

We will be using python file read/write operation for this challenge.

https://www.geeksforgeeks.org/read-a-file-line-by-line-in-python/
</pre>

# Programming Challenge 8 (Bonus) : (Due By 5/28)
<pre>
Copy your code from Challenge 8 into new folder
In this challenge create new file "players.txt" which will store the player name and 
score at the end of the game as below:
raj=5
vir=2
neel=4
sam=1
aarav=3
vihaan=4
hansika=2

When the player enters his name to play the game, if the player has already played the game last time print
Welcome back "playername" your last score was "score"
or else print
Welcome new player "playername"

HINTS: you have to load all the player names and score in a list in the starting of the program from "players.txt"
When you player enters his name you have to loop through the list to find the player last score.  
You will have to split the string "raj=5" as below
playername_score="raj=5"
y=playername_score.split("=")
playername=y[0]
score=y[1]

Enjoy!

</pre>