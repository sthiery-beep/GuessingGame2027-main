# Guessing Game

## What the Game Does
This game is a guessing game about trying to guess a number. There are 3 difficulty levels from 1 to 10, 1 to 100 and 1 to 1000. There is alsoa feature where the game will tell you if your guess is to high or to hot or too low or to cold. When you guess the number correctly then it restarts and you can play again. 

## How to Play
1. Launch up the game
2. Choose your first number to guess by pressing +1 or +10 or -1 or -10, and then press the guess number.
3. Wait until the game tells you what your answer was and then try guessing again
4. Guess until you get the right answer and then press play agin if you want to.

## What I Added How it Works
* **My first feature to this game was adding a way for my game to tell you if your guess was hot or cold. This would help you guess the right answer quicker because insatd of going threw eveyr number you could go from 50 to 25 to 15 and so on.
* **My second feature was adding a difficulty section where you can pick how hard you want the game to be. I made three choices: Easy (1 to 10), Medium (1 to 100), and Hard (1 to 1,000).
## Design Choice & How It Works
* **Some design choices i made was make the text that pops up alittle bigger, and change the colour of the text to a purple. I also chnaged the text that pops up when you guess wring or write and when you win.
* **Why I Made It:** I made these choices because the default text was pretty small and boring to look at. Making it bigger and changing it to purple makes the pop up messages stand out way more on the screen so you notice them right away while playing. I also changed what the messages say for when you guess right, wrong, or win because it makes the game feel more fun and clear instead of just giving basic feedback.

## Credits
* Starter code provided by [Teacher's Name / Course Name][cite: 1].
* Project developed by [Your Name] for Intro to Computer Science.

#How it Works
Easy, Medium, and Hard Modes: When the player selects a difficulty level, the code updates a state variable named maxRange (or selectedDifficulty). When a new game starts, the code calls Int.random(in: 1...maxRange) to generate the secret target number within that specific range.
Hot and Cold Feedback: When a guess is submitted, the code calculates the distance to the answer using abs(targetNumber - userGuess). An if / else if statement checks this distance: if the distance is small (e.g., 5 or less), it sets the hint label to "Hot!" and turns the text red; if the distance is large (e.g., greater than 15), it sets the label to "Cold!" and turns the text blue.

|Test|Chosen Input|Should Happen|Did Happen|
|select difficulty|tap hardmode|Sets max range to 100 and picks a secret number from 1 to 100|As expected|
|hot hint|Target is 50, user guesses 48|Distance is 2; UI shows "Hot!"|As expected|  
|cold hint|Target is 50, user guesses 10|Distance is 40; UI shows "Cold!"|As expected| 


