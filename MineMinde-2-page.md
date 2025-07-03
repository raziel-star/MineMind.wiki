# 🚀 Extending SentinelAI

SentinelAI was built to be *modular, open, and expandable*. This page explains how you can enhance its capabilities with your own features, add-ons, or integrations.

---

## 🧩 Add New Commands

You can add *new commands at runtime* using the in-game chat:


!למד פקודה | קפוץ גבוה | תקפוץ גבוה לשמיים | bot.setControlState('jump', true); setTimeout(() => bot.setControlState('jump', false), 1000);


This command will:
- Add "תקפוץ גבוה לשמיים" as a phrase for "קפוץ גבוה"
- Associate JavaScript code to it
- Save it forever in learned_ai.json

✅ This is real-time, persistent, and requires no restart or retraining!

---

## ⚙ Add Complex Behaviors

Want your bot to mine tunnels, build farms, or protect villages? Just write a *multi-step behavior* using JavaScript and register it as a new command.

Example – tunnel mining:
js
let i = 0;
function digTunnel() {
  if (i >= 10) return;
  const block = bot.blockAt(bot.entity.position.offset(1, 0, 0));
  if (block && bot.canDigBlock(block)) {
    bot.dig(block, () => {
      bot.setControlState('forward', true);
      setTimeout(() => {
        bot.setControlState('forward', false);
        i++;
        digTunnel();
      }, 800);
    });
  }
}
digTunnel();


Then map this to a command like:

!למד פקודה | כרה מנהרה | תכרה לי מנהרה | [put code here]


---

## 🌐 Connect to External Scripts

You can use child_process in bot.js to call external Python or Node.js scripts. For example:

js
const { exec } = require('child_process');
exec('python3 weather.py', (err, stdout, stderr) => {
  if (!err) bot.chat('Weather: ' + stdout.trim());
});


This allows integration with:
- AI APIs
- Real-world sensors
- Voice-to-command tools
- Data loggers

---

## 🕹 Hook into More Events

bot.js supports many events like:
- bot.on('health', fn)
- bot.on('blockUpdate', fn)
- bot.on('death', fn)

You can extend the bot to:
- Auto-heal when health is low
- Build defenses after death
- Say something when hurt

Example:
js
bot.on('health', () => {
  if (bot.health < 10) bot.chat("⚠ I'm hurt!");
});


---

## 🧠 Train with More Data

Edit the learned_ai.json file and add more examples manually:
json
{
  "commands": {
    "בנה גג": "buildRoof();"
  },
  "examples": [
    "תעשה גג",
    "בנה גג לבית שלי"
  ],
  "labels": [
    "בנה גג",
    "בנה גג"
  ]
}


Then retrain the model by running the main Python file again:

python3 SentinelAI.py


---

## 💡 Ideas for Extensions

Here are some awesome features you can build into SentinelAI:

| Feature                 | Description |
|------------------------|-------------|
| Waypoints              | Teach bot to walk to saved locations |
| Farming                | Auto-harvest crops and replant |
| PvP Combat Mode        | Strategically fight other players |
| Voice Commands         | Connect speech-to-text to drive the bot |
| Memory/Context         | Keep conversation history and context |
| Patrol Mode            | Periodically walk around a base |
| Report Generator       | Generate log of actions done by the bot |

---

## 📤 Contribute

Want to share your extensions? Fork the repo on GitHub and submit a pull request with:

- The new command
- JS code
- Chat trigger phrases

We're building a community of smart Minecraft bots – together.

---

Made with ❤ by the MineMind Project.