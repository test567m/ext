# Experiment 1 -- Build a React Application to Demonstrate JSX and Virtual DOM

## Question / Experiment

**Build a React application to demonstrate JSX and Virtual DOM.**

------------------------------------------------------------------------

# Aim

To build a React application that demonstrates **JSX** and **Virtual
DOM** concepts.

------------------------------------------------------------------------

# Software Requirements

-   Node.js
-   React.js
-   Visual Studio Code
-   Web Browser (Chrome/Edge)

------------------------------------------------------------------------

# Steps to Create and Execute

## Step 1: Verify Node.js Installation

``` bash
node -v
npm -v
```

------------------------------------------------------------------------

## Step 2: Create a React Project using Vite

``` bash
npm create vite@latest jsx-demo -- --template react
```

Choose:

-   Install with npm → **Yes**
-   Start now → **Yes**

------------------------------------------------------------------------

## Step 3: Open the Project

``` bash
cd jsx-demo
code .
```

------------------------------------------------------------------------

## Step 4: Run the Application

If the project is not already running:

``` bash
npm run dev
```

Open the URL displayed in the terminal, for example:

    http://localhost:5173

------------------------------------------------------------------------

## Step 5: Edit App.jsx

Open:

    src/App.jsx

Delete the default Vite code and replace it with the following program.

------------------------------------------------------------------------

# Program (App.jsx)

import React, { useState } from "react";

function App() {

  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>JSX and Virtual DOM Demo</h1>

      <p>Count: {count}</p>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}

export default App;
```

------------------------------------------------------------------------

