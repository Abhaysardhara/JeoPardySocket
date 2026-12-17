<div align="center">

# 🎮 JeoPardySocket

**Real-time multiplayer Jeopardy, built on WebSockets.**

Create a room, share its name, and play a full three-round game with friends. Every board click, buzz and score update is synced live.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=flat-square&logo=socketdotio&logoColor=white)
![Handlebars](https://img.shields.io/badge/Handlebars-f0772b?style=flat-square&logo=handlebarsdotjs&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)

</div>

---

## 🎯 Gameplay

| Round | Rules |
|---|---|
| **Round 1** | Pick a question from four categories: Sport, Editorial, Technology and Films |
| **Round 2** | Double points, plus three random **Daily Doubles** that pay double |
| **Final** | One last question worth **1000 points**. The highest score wins |

Correct answers add points and wrong answers subtract them. Wrong answers are tracked per question, and once every player in the room has answered wrong the question closes and the board returns.

## ✨ Features

- 🏠 **Multiple rooms:** any number of independent games run in parallel on one server
- ⚡ **Real-time sync:** board state, current question, scores and players update instantly for everyone in the room
- 🔄 **Late join support:** a player who joins mid-game receives the current board and visited questions
- 💬 **In-game chat** with timestamps
- 🔔 **Sound effects** for the buzzer and Daily Doubles
- 🏆 **Automatic winner detection** at the end of the final round
- 🚀 **Production-minded serving:** gzip compression and long-lived cache headers for static assets

## 🏗️ How It Works

```
Browser (Handlebars views + client-socket.js)
        │  Socket.io events
        ▼
Express + Socket.io server (index.js)
        └── src/socketLogic.js   room state, question flow, scoring
              ├── users.js       players per room, points
              ├── message.js     chat messages
              └── utility.js     random question / Daily Double helpers
```

**Per-room state** is kept on the server: visited questions, current board (1 to 3), Daily Double locations, the wrong-answer list, and whether the room is showing the board or a question. The server broadcasts every change to the whole room, so all players see the same game.

**Main socket events:** `room` (join) · `getQuestion` · `addPoint` · `substractPoint` · `resetGame` · `roomUsers` · `gameState` · `gameEnd`

## 🧰 Tech Stack

Node.js · Express · Socket.io 3 · Handlebars (`hbs`) · Bootstrap · Moment.js · compression · GitHub Actions CI

## 🚀 Getting Started

```bash
git clone https://github.com/Abhaysardhara/JeoPardySocket.git
cd JeoPardySocket
npm install
npm start          # http://localhost:3000   (or set PORT)
```

For development with auto-reload: `npm run restart` (uses nodemon).

To play, open the app in two or more browser tabs, enter a username and the **same room name**.

## 📁 Project Structure

```
├── index.js                 # Express + Socket.io bootstrap
├── routes/routes.js         # HTTP routes
├── src/                     # socketLogic, users, message, utility
├── game/jeopardy_questions.json   # Question bank
├── views/                   # Handlebars templates
├── public/assets/           # CSS, client JS, images, sounds
└── .github/workflows/       # Node.js CI
```

## 🔭 Ideas for Next

- Persist rooms and scores (Redis) so games survive a server restart
- Reconnect handling and spectator mode
- Custom question packs per room

## 👤 Author

**Abhay Sardhara** · [LinkedIn](https://www.linkedin.com/in/abhaysardhara7675/) · [GitHub](https://github.com/Abhaysardhara)

## 📄 License

See [LICENSE](LICENSE).
