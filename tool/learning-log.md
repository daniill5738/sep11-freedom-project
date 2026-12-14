# Tool Learning Log

## Tool: **Next.js**

### 10/25

* Next.js is a framework based on React used to build websites and web applications.
  
* I learned how files and folders can be used to create routes.

* Next.js supports React components, which let developers reuse parts of a website.

* I also learned that JSX lets us write HTML-like code inside JavaScript.
```js
  export default function Home() {
  return (
    <main>
      <h1>Hello World!</h1>
      <p>Welcome to my website.</p>
    </main>
  );
}
```
* `export default` allows Next.js to use this component as the page.

### 11/8

* I learned how to use JavaScript variables inside a Next.js component.

* I experimented with const to create variables that store information.
  
```js
export default function Home() {
  const name = "Daniil";
  const subject = "SEP";

  return (
    <main>
      <h1>Welcome, {name}</h1>
      <p>You are learning {subject}.</p>
    </main>
  );
}
```
* {name} and {subject}: displays the variable values inside JSX
* JSX: allows me to write HTML like code inside the React component.

### 11/15
* I learned how to create interactive buttons using event handlers in Next.js.

* I experimented with `onClick`, which allows a function to run when a user clicks a button.

code shown below:

```js
export default function Home() {
  function startGame() {
    alert("Starting a new game!");
  }

  return (
    <main>
      <h1>MY RPG GAME</h1>
      <button onClick={startGame}>New Game</button>
    </main>
  );
}
```
`function startGame()`: creates a function that runs when called.



`onClick={startGame}`: connects the function to the button.



`alert()`: displays a message when the button is clicked.

### 11/28

- I learned how to use `useState` in Next.js to store information that can change.
- I experimented with making a button that increases a counter every time it is clicked.
  
Code shown below:
```js
"use client";

import { useState } from "react";

export default function Home() {
  const [count, setCount] = useState(0);

  function increaseCount() {
    setCount(count + 1);
  }

  return (
    <main>
      <h1>My Counter</h1>
      <p>Count: {count}</p>
      <button onClick={increaseCount}>Click Me</button>
    </main>
  );
}
```
What I learned from experimenting:
- `useState(0)`: Creates a state variable that starts at 0.
- `count`: Stores the current counter value.
- `setCount()`: Updates the counter value.
- `setCount(count + 1)`: Adds 1 every time the button is clicked.
- `"use client"`: Allows the use of interactive buttons like state and click events.

### 12/5

- I learned how to create reusable components in Next.js.

- I learned how to use props to send information from one component to another.

- I tinkered with creating character cards that display different character names, roles, and moods.

Code shown below:
```js
function CharacterCard({ name, role, mood }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>Role: {role}</p>
      <p>Mood: {mood}</p>
    </div>
  );
}

export default function Home() {
  return (
    <main>
      <h1>My RPG Characters</h1>

      <CharacterCard
        name="Player 1"
        role="Protagonist"
        mood="Ego"
      />

      <CharacterCard
        name="Player 2"
        role="Side Character"
        mood="Happy"
      />
    </main>
  );
}
```

What I learned from tinkering.

- `CharacterCard`: Creates a reusable component that displays character information.

- `props`: Allows me to pass information into a component.

- `{ name, role, mood }`: Receives the information passed into the component.

- `<CharacterCard />`: Displays the component using the information provided.

- `{name}, {role}, {mood}`: Displays the values inside the JSX thingy.

  
### 12/12
- I learned how to use `.map()` in Next.js to display multiple items from an array.

- I tinkered with displaying the characters using an array in my 2d type game.

Code shown below:
```js
export default function Home() {
  const characters = ["Player 1", "Player 2", "AI Mascot"];

  return (
    <main>
      <h1>RPG Characters</h1>
      {characters.map((name) => (
        <p key={name}>{name}</p>
      ))}
    </main>
  );
}
```

What I learned from tinkering with Next.js:

- `.map()`: Goes through an array and displays each item.

- `characters`: Stores the character names.

- `name`: Represents each character.

- `key`: Helps identify each item.
  
## Project: **X**

---

### X/X/XX:
* Text

### X/X/XX:
* Text


<!-- 
* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->
