## Introduction

In this tutorial, we'll build the [tic-tac-toe](https://en.wikipedia.org/wiki/Tic-tac-toe) game from scratch using React and TypeScript.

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

These changes should be reflected in your browser without needing to manual reload the page thanks to the magic of Fast Refresh.