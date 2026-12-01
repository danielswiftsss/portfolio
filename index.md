# Daniel Swift

### Computer Science Student | Aspiring Software Engineer

[Home](./) | [Projects](./projects) | [Resume](./resume)

---

## About Me

I am a Computer Science student at the University of
California, San Diego, interested in software engineering,
game development, and systems programming.

I enjoy solving complex problems, learning new technologies,
and building applications that combine creativity and
technical skills.

## Technical Skills

- **Languages:** C, C#, JavaScript, HTML, CSS
- **Tools:** Git, GitHub, Unity, Linux
- **Concepts:** Data Structures, Algorithms, Memory Management,
  Systems Programming

## Featured Projects

- Custom Memory Allocator
- Unix Shell
- Unity Rock Skipping Game

[View My Projects](./projects)

## Connect With Me

- [GitHub](https://github.com/YOUR-USERNAME)
- [LinkedIn](https://www.linkedin.com/in/YOUR-USERNAME)

---

*Currently seeking software engineering internship opportunities.*

<style>
#dice-container {
    position: fixed;
    bottom: 20px;
    right: 20px;
    z-index: 9999;
    text-align: center;
    font-family: 'Press Start 2P', monospace;
}

#dice {
    background: none;
    border: none;
    cursor: pointer;
    padding: 0;
    transition: transform 0.2s;
    filter: drop-shadow(0 0 6px #ffdc7266);
}

#dice:hover {
    transform: scale(1.15);
}

#dice svg {
    width: 85px;
    height: 85px;
}

#dice-message {
    background: #101322;
    color: #ffdc72;
    padding: 10px;
    border-radius: 5px;
    font-size: 10px;
    margin-bottom: 8px;
}

.rolling {
    animation: diceRoll 0.4s ease;
}

@keyframes diceRoll {
    0%   { transform: rotate(0deg); }
    50%  { transform: rotate(180deg) scale(0.8); }
    100% { transform: rotate(360deg); }
}
</style>

<div id="dice-container">
  <div id="dice-message" aria-live="polite">Roll for luck!</div>
  <button id="dice" onclick="rollDice()" aria-label="Roll D20">
    <svg viewBox="0 0 100 100">
      <polygon
        points="50,4 92,27 92,73 50,96 8,73 8,27"
        fill="#252b45"
        stroke="#ffdc72"
        stroke-width="3"/>
      <path
        d="M50 4 L24 64 L76 64 Z"
        fill="#404868"
        stroke="#ffdc72"
        stroke-width="1.5"/>
      <path
        d="M8 27 L24 64 L8 73
           M24 64 L50 96 L76 64
           L92 73 M76 64 L92 27"
        fill="none"
        stroke="#ffdc72"
        stroke-width="1.5"/>
      <text id="dice-number"
        x="50" y="53"
        text-anchor="middle"
        font-size="25"
        font-weight="bold"
        font-family="monospace"
        fill="#ffdc72">20</text>
    </svg>
  </button>
</div>

<script>
function rollDice() {
    let dice = document.getElementById("dice");
    let number = document.getElementById("dice-number");
    let message = document.getElementById("dice-message");

    dice.disabled = true;
    dice.classList.add("rolling");
    message.innerText = "Rolling...";
    message.style.color = "#ffdc72";

    let animation = setInterval(() => {
        number.textContent =
            Math.floor(Math.random() * 20) + 1;
    }, 50);

    setTimeout(() => {
        clearInterval(animation);

        let result = Math.floor(Math.random() * 20) + 1;

        number.textContent = result;
        dice.classList.remove("rolling");
        dice.disabled = false;

        if (result === 20) {
            message.innerText = "NATURAL 20!";
            message.style.color = "#4ade80";
        } else if (result === 1) {
            message.innerText = "Critical Failure!";
            message.style.color = "#f87171";
        } else {
            message.innerText = "You rolled a " + result + "!";
        }
    }, 400);
}
</script>
