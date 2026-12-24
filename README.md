# rock-paper-scissors-game
#A simple rock,paper,scissors python code 

import random

print("Let's play rock paper scissors")

h = input()

e = h.strip()

u = e.lower()

w = "You win!!!"  # not to write the word each time

l = "You lose"

s = ['rock', 'paper', 'scissors']

computer = random.choice(s)

if u == "":  # if user doesn't give any value and press " enter "

    print("choose rock,paper or scissors,lets start a new game")

elif u not in s:  # if user enter the wrong word

    print('choose only "rock","paper" or "scissors"')

else:

    if u in s:
        print(computer)
        if computer == u:
            print("tie")
        elif computer == "rock" and u == "paper":

            print(w)
        elif computer == "paper" and u == "scissors":

            print(w)
        elif computer == "scissors" and u == "rock":

            print(w)
        else:

            print(l) 
