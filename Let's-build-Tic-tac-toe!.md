## Introduction

In this workshop, we'll build the [tic-tac-toe](https://en.wikipedia.org/wiki/Tic-tac-toe) game from scratch using React and TypeScript.

* **Time:** ~1 hour.
* **Difficulty:** Beginner-intermediate.

## What is tic-tac-toe?

>**Tic-tac-toe** (American English), **noughts and crosses** (Commonwealth English), or **Xs and Os** (Irish English) is a paper-and-pencil game for two players who take turns marking the spaces in a three-by-three grid with _X_ or _O_. The player who succeeds in placing three of their marks in a horizontal, vertical, or diagonal row is the winner. It is a solved game, with a forced draw assuming best play from both players.

<img src="https://user-images.githubusercontent.com/1527164/191383138-150077cb-23fc-4aca-b391-321abf41b6ab.png" width="480" />

Source: https://en.wikipedia.org/wiki/Tic-tac-toe

## Setup

We'll be using [Create React App](https://reactjs.org/docs/create-a-new-react-app.html#create-react-app) for this project. To start, let's make sure we're using the LTS version of Node.js with NVM:

```
nvm install --lts
nvm use --lts
```

You should see:

```
Now using node v16.17.0 (npm v8.15.0)
```

## Create the project

Let's create the project with Create React App. We'll use the TypeScript template as we want to use TypeScript for this project.

Run the following:

```
npx create-react-app tictactoe --template typescript
```

If successful, you'll see the following:

```
We suggest that you begin by typing:

  cd tictactoe
  npm start

Happy hacking!
```

Let's do exactly that, run `cd tictactoe` and `npm start`.

This will start `webpack-dev-server` and the app will open in a new tab at the default address http://localhost:3000.

You should now see a lovely spinning React logo:

<img width="543" alt="Screen Shot 2022-09-21 at 10 09 27 am" src="https://user-images.githubusercontent.com/1527164/191386216-2d2f02bc-d508-4604-86bc-5686c28c6d6f.png">

## Starting fresh

Let's remove most of the boilerplate code in the main app file so we have a blank canvas to work with.

Your `src/App.tsx` file should look like this:

```jsx
import React from 'react';
import './App.css';

function App() {
  return (
    <div className="App">
      <p>Hello</p>
    </div>
  );
}

export default App;
```

Let's also remove all the existing styles in `src/App.css`.

These changes should be reflected in your browser without needing to manually reload the page thanks to the magic of Fast Refresh.

## Game board data structure

A standard tic-tac-toe game board is a 3x3 grid but I want to make this a little more challenging by allowing a customizable game board size, e.g. 4x4, 5x5, 6x6, etc.

**Note:** From here onwards I will place code snippets in collapsible "Solution" panels. This will give you the opportunity to code the solution yourself. If you get stuck, you can always expand the panel to view the example solution.

**Tasks**

1. Create a constant to store our game board size.
2. Create some constants for our possible board values, e.g. 'X', 'O' and empty. How should we store these?
3. Create and initialise an "initial game board" variable. This will represent the default empty state of the NxN grid. There are a few different data structures you could use for this, e.g. multidimensional vs flat.

<details>
<summary>Solution</summary>

For this project, I decided to use a [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) object to represent the game board. But you can also use a 2D array. Maps are similar to regular JS objects but have handy getter and setter methods.

For the possible board values, I decided to store these in an [Enum](https://www.typescriptlang.org/docs/handbook/enums.html). Enums are a TypeScript-specific language feature and one of the few features which is not a type-level extension of JavaScript.

Here's what I have so far:

```ts
const BOARD_SIZE = 3;

enum Cell {
  Empty = '',
  X = 'X',
  O = 'O',
}

const initialBoard = new Map<string, Cell>();

for (let i = 0; i < BOARD_SIZE; i++) {
  for (let j = 0; j < BOARD_SIZE; j++) {
    initialBoard.set(`${i}_${j}`, Cell.Empty);
  }
}
```

**Note:** This code is placed **outside** of the component (just below the imports).

Take note of this line:

```ts
const initialBoard = new Map<string, Cell>();
```

This is our first line that contains TypeScript syntax. The angle bracket syntax here represents a [Generic](https://www.typescriptlang.org/docs/handbook/2/generics.html). This lets us define the shape of our map for future usage, i.e. each map entry will have a `string` key (e.g. `'1_1'`, `'2_2'`, etc.) and a `Cell` value (i.e. `''` or `'X'` or `'O'`).

You can try console logging `initialBoard` to see the result of these for loops:

```ts
console.log( initialBoard );
```

You should see the following:

<img width="162" alt="Screen Shot 2022-09-21 at 11 07 53 am" src="https://user-images.githubusercontent.com/1527164/191391744-2661fa64-6431-4eac-8eb8-0082f1254773.png">

</details>

## Render the game board

Now that we have some basic data structures in place we can begin rendering the game board.

But first, let's think about what we're actually trying to build here.

Tic-tac-toe is a 2 player game. Each player takes turns placing an `X` or `O` on the game board with the aim of having 3 of their marks in a row either horizontally, vertically or diagonally.

So, for a 3x3 grid, we need a total of 9 cells (buttons) for the players to interact with.

**Tasks**
1. Create and initialise some state in the `App` component to store the game board state.
2. Loop through that state to render a basic game board (don't worry about styles for now). Each button in the grid should represent the state of the corresponding cell and contain the appropriate mark, i.e. `X` or `O` or empty.

<details>
<summary>Solution</summary>

My `App` component now looks like this:

```jsx
import React, { useState } from 'react';
import './App.css';

const BOARD_SIZE = 3;

enum Cell {
  Empty = '',
  X = 'X',
  O = 'O',
}

const initialBoard = new Map<string, Cell>();

for (let i = 0; i < BOARD_SIZE; i++) {
  for (let j = 0; j < BOARD_SIZE; j++) {
    initialBoard.set(`${i}_${j}`, Cell.Empty);
  }
}

function App() {
  const [board, setBoard] = useState(initialBoard);

  return (
    <div className="App">
      {Array.from(board.entries()).map(([key, value]) => (
        <button
          key={key}
          type="button"
        >
          { value }
        </button>
      ))}
    </div>
  );
}

export default App;
```

Note that because I decided to use a `Map` object to represent the board state I am able to simply map over each entry in `board` to render the game board.

In the browser, you should see 9 small buttons in a horizontal line.
</details>

## Styles

We now have some buttons but it doesn't really look like a tic-tac-toe game board at the moment. Let's add some CSS to fix that.

I'll skip the tasks for this step to save a little time as this workshop is more focused on React and TypeScript rather than styling. Please see the solution below.

<details>
<summary>Solution</summary>

I have modified the markup a little to support the new styles:

```jsx
function App() {
  const [board, setBoard] = useState(initialBoard);

  return (
    <div className="App">
      <div
        className="board"
        style={ { width: `${(BOARD_SIZE * 100) + (BOARD_SIZE - 1) * 5}px` } }
      >
        {Array.from(board.entries()).map(([key, value]) => (
          <button
            className={`cell${value !== Cell.Empty ? ` cell-${value.toLowerCase()}` : ''}`}
            key={key}
            type="button"
          >
            {value && <span className="sr-only">{value}</span>}
          </button>
        ))}
      </div>
    </div>
  );
}
```

And here is the full set of `App.css` styles for the final version of the project: 

```css
.App {
  align-items: center;
  display: flex;
  flex-direction: column;
  height: 100vh;
  justify-content: center;
}

h2 {
  margin: 0 0 40px;
}

.sr-only:not(:focus):not(:active) {
  clip: rect(0 0 0 0);
  clip-path: inset(50%);
  height: 1px;
  overflow: hidden;
  position: absolute;
  white-space: nowrap;
  width: 1px;
}

.board {
  background-color: #000;
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
}

.cell {
  align-items: center;
  background-color: #fff;
  border: 0;
  display: flex;
  height: 100px;
  justify-content: center;
  padding: 0;
  padding: 15px;
  position: relative;
  width: 100px;
}

.cell:not(:disabled) {
  cursor: pointer;
}

.cell-o:before {
  border-radius: 50%;
  border: 8px solid #f00;
  box-sizing: border-box;
  content: '';
  display: block;
  height: 100%;
  width: 100%;
}

.cell-x:before, .cell-x:after {
  background-color: #00f;
  border-radius: 10px;
  content: '';
  display: block;
  height: calc(100% - 15px);
  position: absolute;
  width: 10px;
}

.cell-x:before {
  rotate: 45deg;
}

.cell-x:after {
  rotate: -45deg;
}

.restart-game {
  margin: 40px 0 0;
}
```

You should now have an empty game board:

<img width="336" alt="Screen Shot 2022-09-21 at 12 51 14 pm" src="https://user-images.githubusercontent.com/1527164/191403498-fddd5591-a0b4-43e6-8064-b0afc8b9efaf.png">

Let's add some temporary code after the `for` loops to make sure everything is rendering properly:

```ts
initialBoard.set('0_0', Cell.X);
initialBoard.set('0_1', Cell.O);
initialBoard.set('1_1', Cell.X);
initialBoard.set('1_2', Cell.O);
initialBoard.set('2_2', Cell.X);
initialBoard.set('2_0', Cell.O);
```

The game board should now look like this:

<img width="331" alt="Screen Shot 2022-09-21 at 12 56 45 pm" src="https://user-images.githubusercontent.com/1527164/191404272-c5e5779a-66e7-4273-bfc4-8e585ed2115b.png">

**Note:** Fast Refresh **does not** update a component's local state between code changes so in this instance you'll need to manually reload the browser to see the changes. Keep this in mind as we progress through this workshop. 

</details>

## Taking turns

We now have a board but no way for our players to interact with it. Let's let our players take their turns.

**Tasks**
1. Create and initialise some state in the `App` component to store whose turn it is. Let's randomise the initial state so it randomly chooses who goes first.
2. Add an `onClick` handler to the board buttons. It should update the board state depending on whose turn it is. Each button can only be clicked once. Toggle the turn to the other player after each click. Don't worry about adding any win condition logic at this stage. 
3. Add a message above the board to indicate whose turn it is, e.g. "X Turn" or "O Turn".

<details>
<summary>Solution</summary>

My `App` component now looks like this.

```jsx
function App() {
  const [board, setBoard] = useState(initialBoard);
  const [isXTurn, setIsXTurn] = useState(Math.random()>=0.5);

  return (
    <div className="App">
      <h2>{isXTurn ? 'X' : 'O'} Turn</h2>
      <div
        className="board"
        style={ { width: `${(BOARD_SIZE * 100) + (BOARD_SIZE - 1) * 5}px` } }
      >
        {Array.from(board.entries()).map(([key, value]) => (
          <button
            className={`cell${value !== Cell.Empty ? ` cell-${value.toLowerCase()}` : ''}`}
            disabled={value !== Cell.Empty}
            key={key}
            onClick={() => {
              const newBoard = new Map(board).set(key, isXTurn ? Cell.X : Cell.O);
              setBoard(newBoard);

              setIsXTurn(!isXTurn);
            }}
            type="button"
          >
            {value && <span className="sr-only">{value}</span>}
          </button>
        ))}
      </div>
    </div>
  );
}
```

Take note of how we update the board state in the `onClick` handler. In React, we never want to directly update state variables, i.e. we shouldn't directly update the `board` variable, instead, we want to update the `board` state via the setter that the `setState` hook provides, i.e. `setBoard`. You can read more about the `useState` hook here → https://reactjs.org/docs/hooks-state.html
</details>

When implemented, each player will be able to take turns but there is no win or draw state:

<img width="396" alt="Screen Shot 2022-09-21 at 3 17 45 pm" src="https://user-images.githubusercontent.com/1527164/191420196-6daba6f5-d3be-4244-bde5-0799122969b4.png">

## Win conditions

Let's now implement the win condition logic.

**Tasks**
1. Create and initialise some state in the `App` component to store the winning player.
2. Create 3 functions outside of the component to detect the 3 winning conditions, i.e. `isHorizontalWinner`, `isVerticalWinner` and `isDiagonalWinner`.
3. Call these functions in the game board button's `onClick` handler and update the game-winner state as necessary.
4. When someone wins, replace the "X Turn" / "O Turn" message with the game result, e.g. "X won!" or "O won!".
5. If someone wins, disable the board buttons to prevent additional turns.
6. Try to increase the board size via the `BOARD_SIZE` variable, does the win condition logic still work as expected?

To give you a head start, see an example implementation of the `isHorizontalWinner` function below:

```jsx
const isHorizontalWinner = (board: Map<string, Cell>, lastRow: number, lastCol: number) => {
  const lastCell = board.get(`${lastRow}_${lastCol}`);

  for (let i = 0; i < BOARD_SIZE; i++) {
    if (board.get(`${lastRow}_${i}`) !== lastCell) {
      return false;
    }
  }

  return true;
};
```

<details>
<summary>Solution</summary>

Here are the 3 win condition functions:

```ts
const isHorizontalWinner = (board: Map<string, Cell>, lastRow: number, lastCol: number) => {
  const lastCell = board.get(`${lastRow}_${lastCol}`);

  for (let i = 0; i < BOARD_SIZE; i++) {
    if (board.get(`${lastRow}_${i}`) !== lastCell) {
      return false;
    }
  }

  return true;
};

const isVerticalWinner = (board: Map<string, Cell>, lastRow: number, lastCol: number) => {
  const lastCell = board.get(`${lastRow}_${lastCol}`);

  for (let i = 0; i < BOARD_SIZE; i++) {
    if (board.get(`${i}_${lastCol}`) !== lastCell) {
      return false;
    }
  }

  return true;
};

const isDiagonalWinner = (board: Map<string, Cell>, lastRow: number, lastCol: number) => {
  const lastCell = board.get(`${lastRow}_${lastCol}`);

  if (lastRow === lastCol) {
    for (let i = 0; i < BOARD_SIZE; i++) {
      if (board.get(`${i}_${i}`) !== lastCell) {
        return false;
      }
    }
  } else {
    for (let i = 0; i < BOARD_SIZE; i++) {
      if (board.get(`${i}_${BOARD_SIZE - 1 - i}`) !== lastCell) {
        return false;
      }
    }
  }

  return true;
};
```

And this is what the `App` component looks like after calling these functions:

```jsx
function App() {
  const [board, setBoard] = useState(initialBoard);
  const [isXTurn, setIsXTurn] = useState(Math.random()>=0.5);
  const [winner, setWinner] = useState<Cell>(Cell.Empty);

  return (
    <div className="App">
      <h2>
        {winner !== Cell.Empty ? (
          <span>{winner} won!</span>
        ) : (
          <span>{isXTurn ? 'X' : 'O'} Turn</span>
        )}
      </h2>
      <div
        className="board"
        style={ { width: `${(BOARD_SIZE * 100) + (BOARD_SIZE - 1) * 5}px` } }
      >
        {Array.from(board.entries()).map(([key, value]) => (
          <button
            className={`cell${value !== Cell.Empty ? ` cell-${value.toLowerCase()}` : ''}`}
            disabled={value !== Cell.Empty || winner !== Cell.Empty}
            key={key}
            onClick={() => {
              const newBoard = new Map(board).set(key, isXTurn ? Cell.X : Cell.O);
              setBoard(newBoard);

              const [row, col] = key.split('_').map(Number);

              if (
                isHorizontalWinner(newBoard, row, col)
                || isVerticalWinner(newBoard, row, col)
                || isDiagonalWinner(newBoard, row, col)
              ){
                setWinner(isXTurn ? Cell.X : Cell.O);
                return;
              }

              setIsXTurn(!isXTurn);
            }}
            type="button"
          >
            {value && <span className="sr-only">{value}</span>}
          </button>
        ))}
      </div>
    </div>
  );
}
```
</details>

At this point, the app should correctly detect all possible win conditions and display the result as expected:

<img width="350" alt="Screen Shot 2022-09-21 at 3 36 16 pm" src="https://user-images.githubusercontent.com/1527164/191422672-a5c7dd89-8515-4d78-9644-72a3f88ed4f8.png">

## Draw condition

Most games of tac-tac-toe end in a draw, so let's implement the draw logic now.

**Tasks**

1. Create and initialise some state in the `App` component to store the draw state.
2. Add logic to the game board button's `onClick` handler and update the draw state as necessary.
3. In the event of a draw, replace the "X Turn" / "O Turn" message with "Draw!".

<details>
<summary>Solution</summary>

After implementing the draw logic the `App` component now looks like this:

```jsx
function App() {
  const [board, setBoard] = useState(initialBoard);
  const [isXTurn, setIsXTurn] = useState(Math.random()>=0.5);
  const [winner, setWinner] = useState<Cell>(Cell.Empty);
  const [isDraw, setIsDraw] = useState(false);

  return (
    <div className="App">
      <h2>
        {winner !== Cell.Empty ? (
          <>
            <span>{winner} won!</span>
          </>
        ) : isDraw ? (
          <span>Draw!</span>
        ) : (
          <span>{isXTurn ? 'X' : 'O'} Turn</span>
        )}
      </h2>
      <div
        className="board"
        style={ { width: `${(BOARD_SIZE * 100) + (BOARD_SIZE - 1) * 5}px` } }
      >
        {Array.from(board.entries()).map(([key, value]) => (
          <button
            className={`cell${value !== Cell.Empty ? ` cell-${value.toLowerCase()}` : ''}`}
            disabled={value !== Cell.Empty || winner !== Cell.Empty}
            key={key}
            onClick={() => {
              const newBoard = new Map(board).set(key, isXTurn ? Cell.X : Cell.O);
              setBoard(newBoard);

              const [row, col] = key.split('_').map(Number);

              if (
                isHorizontalWinner(newBoard, row, col)
                || isVerticalWinner(newBoard, row, col)
                || isDiagonalWinner(newBoard, row, col)
              ){
                setWinner(isXTurn ? Cell.X : Cell.O);
                return;
              }

              if (!Array.from(newBoard.values()).some( cell => cell === Cell.Empty)) {
                setIsDraw(true);
                return;
              }

              setIsXTurn(!isXTurn);
            }}
            type="button"
          >
            {value && <span className="sr-only">{value}</span>}
          </button>
        ))}
      </div>
    </div>
  );
}
```
</details>

At this point, the app should correctly detect the draw state and display the result as expected:

<img width="339" alt="Screen Shot 2022-09-21 at 4 06 35 pm" src="https://user-images.githubusercontent.com/1527164/191426834-7e48ddc8-179a-42ca-8e86-28434af518c7.png">

## Restart game button

The game is now in a playable state but it's not possible to restart the game without reloading the browser.

**Tasks**
1. Add a "Restart game" button below the game board, it's visible at all times.
2. When clicked, it will reset the app state to the initial state and allow the players to start a new game.

<details>
<summary>Solution</summary>

The "Restart game" button should look something like this:

```jsx
<button
  className="restart-game"
  type="button"
  onClick={() => {
    setBoard(initialBoard);
    setIsXTurn(Math.random()>=0.5);
    setWinner(Cell.Empty);
    setIsDraw(false);
  }}
>
  Restart game
</button>
```

And here's what the `App` component looks like with the "Restart game" button:

```jsx
function App() {
  const [board, setBoard] = useState(initialBoard);
  const [isXTurn, setIsXTurn] = useState(Math.random()>=0.5);
  const [winner, setWinner] = useState<Cell>(Cell.Empty);
  const [isDraw, setIsDraw] = useState(false);

  return (
    <div className="App">
      <h2>
        {winner !== Cell.Empty ? (
          <>
            <span>{winner} won!</span>
          </>
        ) : isDraw ? (
          <span>Draw!</span>
        ) : (
          <span>{isXTurn ? 'X' : 'O'} Turn</span>
        )}
      </h2>
      <div
        className="board"
        style={ { width: `${(BOARD_SIZE * 100) + (BOARD_SIZE - 1) * 5}px` } }
      >
        {Array.from(board.entries()).map(([key, value]) => (
          <button
            className={`cell${value !== Cell.Empty ? ` cell-${value.toLowerCase()}` : ''}`}
            disabled={value !== Cell.Empty || winner !== Cell.Empty}
            key={key}
            onClick={() => {
              const newBoard = new Map(board).set(key, isXTurn ? Cell.X : Cell.O);
              setBoard(newBoard);

              const [row, col] = key.split('_').map(Number);

              if (
                isHorizontalWinner(newBoard, row, col)
                || isVerticalWinner(newBoard, row, col)
                || isDiagonalWinner(newBoard, row, col)
              ){
                setWinner(isXTurn ? Cell.X : Cell.O);
                return;
              }

              if (!Array.from(newBoard.values()).some( cell => cell === Cell.Empty)) {
                setIsDraw(true);
                return;
              }

              setIsXTurn(!isXTurn);
            }}
            type="button"
          >
            {value && <span className="sr-only">{value}</span>}
          </button>
        ))}
      </div>
      <button
        className="restart-game"
        type="button"
        onClick={() => {
          setBoard(initialBoard);
          setIsXTurn(Math.random()>=0.5);
          setWinner(Cell.Empty);
          setIsDraw(false);
        }}
      >
        Restart game
      </button>
    </div>
  );
}
```
</details>

## Confetti 🎉

The game is now complete but winning feels a little anticlimactic. Let's make the end game more exciting by adding some confetti to the win screen.

**Tasks**

1. Find and install a React confetti npm package.
2. The confetti component should be displayed when a player wins the game.

<details>
<summary>Solution</summary>

First, we need to stop webpack in the terminal with `Ctrl+C`.

Then install the confetti package by running:

```
npm install react-confetti
```

Then restart webpack with:

```
npm start
```

Then I simply imported the `react-confetti` package into the app and added a `<Confetti />` component.

Here's what the final app code looks like:

```jsx
import React, { useState } from 'react';
import Confetti from 'react-confetti'
import './App.css';

const BOARD_SIZE = 3;

enum Cell {
  Empty = '',
  X = 'X',
  O = 'O',
}

const initialBoard = new Map<string, Cell>();

for (let i = 0; i < BOARD_SIZE; i++) {
  for (let j = 0; j < BOARD_SIZE; j++) {
    initialBoard.set(`${i}_${j}`, Cell.Empty);
  }
}

const isHorizontalWinner = (board: Map<string, Cell>, lastRow: number, lastCol: number) => {
  const lastCell = board.get(`${lastRow}_${lastCol}`);

  for (let i = 0; i < BOARD_SIZE; i++) {
    if (board.get(`${lastRow}_${i}`) !== lastCell) {
      return false;
    }
  }

  return true;
};

const isVerticalWinner = (board: Map<string, Cell>, lastRow: number, lastCol: number) => {
  const lastCell = board.get(`${lastRow}_${lastCol}`);

  for (let i = 0; i < BOARD_SIZE; i++) {
    if (board.get(`${i}_${lastCol}`) !== lastCell) {
      return false;
    }
  }

  return true;
};

const isDiagonalWinner = (board: Map<string, Cell>, lastRow: number, lastCol: number) => {
  const lastCell = board.get(`${lastRow}_${lastCol}`);

  if (lastRow === lastCol) {
    for (let i = 0; i < BOARD_SIZE; i++) {
      if (board.get(`${i}_${i}`) !== lastCell) {
        return false;
      }
    }
  } else {
    for (let i = 0; i < BOARD_SIZE; i++) {
      if (board.get(`${i}_${BOARD_SIZE - 1 - i}`) !== lastCell) {
        return false;
      }
    }
  }

  return true;
};

function App() {
  const [board, setBoard] = useState(initialBoard);
  const [isXTurn, setIsXTurn] = useState(Math.random()>=0.5);
  const [winner, setWinner] = useState<Cell>(Cell.Empty);
  const [isDraw, setIsDraw] = useState(false);

  return (
    <div className="App">
      <h2>
        {winner !== Cell.Empty ? (
          <>
            <span>{winner} won!</span>
            <Confetti />
          </>
        ) : isDraw ? (
          <span>Draw!</span>
        ) : (
          <span>{isXTurn ? 'X' : 'O'} Turn</span>
        )}
      </h2>
      <div
        className="board"
        style={ { width: `${(BOARD_SIZE * 100) + (BOARD_SIZE - 1) * 5}px` } }
      >
        {Array.from(board.entries()).map(([key, value]) => (
          <button
            className={`cell${value !== Cell.Empty ? ` cell-${value.toLowerCase()}` : ''}`}
            disabled={value !== Cell.Empty || winner !== Cell.Empty}
            key={key}
            onClick={() => {
              const newBoard = new Map(board).set(key, isXTurn ? Cell.X : Cell.O);
              setBoard(newBoard);

              const [row, col] = key.split('_').map(Number);

              if (
                isHorizontalWinner(newBoard, row, col)
                || isVerticalWinner(newBoard, row, col)
                || isDiagonalWinner(newBoard, row, col)
              ){
                setWinner(isXTurn ? Cell.X : Cell.O);
                return;
              }

              if (!Array.from(newBoard.values()).some( cell => cell === Cell.Empty)) {
                setIsDraw(true);
                return;
              }

              setIsXTurn(!isXTurn);
            }}
            type="button"
          >
            {value && <span className="sr-only">{value}</span>}
          </button>
        ))}
      </div>
      <button
        className="restart-game"
        type="button"
        onClick={() => {
          setBoard(initialBoard);
          setIsXTurn(Math.random()>=0.5);
          setWinner(Cell.Empty);
          setIsDraw(false);
        }}
      >
        Restart game
      </button>
    </div>
  );
}

export default App;
```

</details>

At this point, confetti should be displayed when a player wins the game:

<img width="639" alt="Screen Shot 2022-09-21 at 4 24 29 pm" src="https://user-images.githubusercontent.com/1527164/191429689-b5c837ec-1992-4f43-8dc6-5b73b748cdfd.png">

That's all for this workshop! I hope it was interesting.