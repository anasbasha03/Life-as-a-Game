# Life As A Game

A to-do list that plays like a game. Finish your daily tasks to earn XP, level up and keep your streak alive.

**[Open the app](https://anasbasha03.github.io/Life-as-a-Game/)**: it runs in any browser, with no sign-up.

![Dashboard with level, streak, daily tasks and weekly overview](docs/media/dashboard.png)

## Features

- **Tasks and XP:** every finished task earns 20 XP. Each level needs 40 XP more than the one before.
- **Streaks:** finish all tasks in a day and your streak grows. Miss one and it starts again.
- **Weekly overview:** green for days you won, red for days you missed.
- **Automatic daily reset:** tasks are unticked at midnight, with a countdown to the next day.
- **Saved in your browser:** no account and no server. Your data stays on your device.

## Built with

HTML, CSS and plain JavaScript, with no frameworks or libraries. Progress is kept in the browser's `localStorage`.

| File | What it holds |
|---|---|
| `index.html` | page structure |
| `style.css` | layout, colors and animations |
| `script.js` | tasks, XP and levels, streaks, daily reset, saving |

## Run it yourself

Download the project and open `index.html` in a browser. There is nothing to install.

## Known limits

- Progress is stored per browser. A second device starts from zero, and clearing browser data deletes it.
- "Monthly Stats" counts the current task list; it does not keep a history for the month yet.

## Ideas for later

Cloud sync, achievements, sound effects and a light theme.

## License

Free to use for learning and personal productivity.
