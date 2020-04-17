## # Aarav's Page

Challenge 3
import random 
  
print("Number guessing game") 
  
number = random.randint(1, 101) 
  

chances = 0
  
print("Guess a number (between 1 and 101):")  
  

while chances < 5: 
      
    guess = int(input()) 
      
    if guess == number: 
          
        print("You Won!!") 
        break
          
    elif guess < number: 
        print("You guessed low.") 
  
    else: 
        print("You guessed high.") 
          
    chances += 1
          
          
if not chances < 5: 
    print("You Lose!!! The number is", number) 
