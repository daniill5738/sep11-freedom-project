# Entry 2
##### 12/18/26

## Context

Since my first blog entry, I know more things about Next.js and how it works. Instead of only learning how to install and run the framework, I have started tinkering more with its features and how they can be used in web development. For my Freedom Project, Ethan and I are developing a 2D RPG with a storyline inspired by games like Undertale and Deltarune. Furthermore, our game focuses on mental health and how stress can build up over time. We want people to know this worldwide issue and to explore different rooms, interact with characters, complete quests, and make choices throughout the story. I want to use the knowledge I gained from Next.js to help develop the game more.

## EDP (Engineering Design Process)

During the engineering design process, Ethan and I continued planning our game and dividing the responsibilities. Additionally, we decided to use different tools based on what each of us would be working on. I am responsible for learning Next.js for development and using LibreSprite to create pixel art for our character designs, while Ethan is using Godot for game development and PocketBase for the backend.

We also discussed the main features we want to include, such as an apartment setting, multiple rooms, a roommate character, and different quests. One of our main goals is to include a main menu (GUI) with three options, New Game, Continue, and Settings. This gives us a MVP starting point for the game's features before developing the rest of the project.

## Tinkering With the Tool

While tinkering with Next.js, I learned more about how components work and routes aswell. Routes allow different pages to be accessed through URLs, while components allow developers to reuse the sections of code. I also learned about JSX, which allows me to write HTML elements inside JavaScript.

For example, I practiced making a component:
```js
export default function Home() {
  return (
    <main>
      <h1>Welcome to My Game</h1>
      <p>Start your adventure.</p>
    </main>
  );
}
```
This code creates a simple page with a heading and paragraph. I also practiced using variables in JavaScript:
```js
const name = "Daniil";
const subject = "SEP";
```
These examples helped me understand how JavaScript and JSX work together when creating pages. I am still learning how to connect these concepts and use them to build more complex interfaces. Eventually, I want to use these skills to create the main menu and other pages for our game.

## Skills

Some of the skills I have been developing while learning Next.js are collaboration and problem decomposition.

### Collaboration

Collaboration is important because Ethan and I are working together to develop our game. Since we are using different tools, we have to divide responsibilities and communicate with each other. For example, I am focusing on Next.js and LibreSprite, while Ethan is working with Godot and PocketBase. We need to collaborate in order for our game to succeed.
### Problem Decomposition

Problem decomposition means breaking a larger task into smaller things. I use this skill when learning Next.js because there are many different concepts to understand. Instead of trying to learn everything at once, I focus on learning about Next.js step by step and  understanding each concept before combining them to make our game. This also helps with our game because we can work on individual features, such as the main menu and different pages, before putting everything together.

[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)
