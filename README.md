## ✊✋✌️ Rock, Paper, Scissors

A simple JavaScript game where the player chooses **rock**, **paper**, or **scissors**, and the computer makes a random choice. The winner is decided based on the classic game rules.

---

### 📜 Description
- User selects one of: `rock`, `paper`, or `scissors`.
- Computer randomly selects one of the three options.
- The program compares choices and declares the winner or a tie.
- Includes a cheat code `"bomb"` for an automatic win.

---

### 💻 Code
```javascript
// Get user's choice
const getUserChoice = userInput => {
  userInput = userInput.toLowerCase();
  if (userInput === 'rock' || userInput === 'paper' || userInput === 'scissors' || userInput === 'bomb') {
    return userInput;
  } else {
    console.log('Error: Invalid choice. Please choose rock, paper, or scissors.');
  }
};

// Get computer's choice
const getComputerChoice = () => {
  const randomNumber = Math.floor(Math.random() * 3);
  switch (randomNumber) {
    case 0:
      return 'rock';
    case 1:
      return 'paper';
    case 2:
      return 'scissors';
  }
};

// Determine winner
const determineWinner = (userChoice, computerChoice) => {
  if (userChoice === 'bomb') {
    return 'You win with the secret code!';
  }
  if (userChoice === computerChoice) {
    return "It's a tie!";
  }
  if (userChoice === 'rock') {
    return computerChoice === 'paper' ? 'Computer wins!' : 'You win!';
  }
  if (userChoice === 'paper') {
    return computerChoice === 'scissors' ? 'Computer wins!' : 'You win!';
  }
  if (userChoice === 'scissors') {
    return computerChoice === 'rock' ? 'Computer wins!' : 'You win!';
  }
};

// Play the game
const playGame = () => {
  const userChoice = getUserChoice('rock'); // Change choice here
  const computerChoice = getComputerChoice();
  console.log(`You chose: ${userChoice}`);
  console.log(`The computer chose: ${computerChoice}`);
  console.log(determineWinner(userChoice, computerChoice));
};

// Start game
playGame();
```

---

### 📦 Example Output
```
You chose: rock
The computer chose: scissors
You win!
```

Another possible run:
```
You chose: paper
The computer chose: scissors
Computer wins!
```

---

### 🎯 Skills Learned
- Functions with parameters and return values
- Using `Math.random()` for random selection
- Conditional statements and game logic
- String methods like `.toLowerCase()`
