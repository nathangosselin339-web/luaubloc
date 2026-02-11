# 🎮 LuauBloc - Visual Roblox Scripting

**Build Roblox scripts with blocks - Just like Scratch!**

[![Lua](https://img.shields.io/badge/Lua-2C2D72?style=for-the-badge&logo=lua&logoColor=white)](https://www.lua.org/)
[![Roblox](https://img.shields.io/badge/Roblox-000000?style=for-the-badge&logo=roblox&logoColor=white)](https://www.roblox.com/)
[![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Blockly](https://img.shields.io/badge/Blockly-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://developers.google.com/blockly)
[![GitHub Stars](https://img.shields.io/github/stars/nathangosselin339-web/luaubloc?style=for-the-badge)](https://github.com/nathangosselin339-web/luaubloc/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=for-the-badge)](https://github.com/nathangosselin339-web/luaubloc/pulls)

---

## ✨ Features

- 🧩 **Scratch-Style Interface** - Familiar drag-and-drop block programming for easy learning
- 🎮 **8 Easy Categories** - Events, Parts, Player, Control, Math, Variables, Text, and Effects
- 🎨 **Color-Coded Blocks** - Each category has its own color for quick identification
- 🚀 **Real-Time Luau Code Generation** - Watch your blocks turn into real Roblox scripts instantly
- 📱 **Mobile-Friendly** - Code on any device, anywhere
- 🎯 **Beginner-Friendly** - Perfect for kids learning Roblox game development
- 🔥 **Roblox-Specific Blocks** - Blocks designed specifically for Roblox Studio scripting

---

## 🚀 Quick Start

### Installation

```bash
# Clone the repository
git clone https://github.com/nathangosselin339-web/luaubloc.git
cd luaubloc

# Install dependencies
pip install -r requirements.txt

# Run the application
python app.py
```

### How to Use

1. **Drag Blocks** - Select blocks from the categories on the left
2. **Snap Together** - Connect blocks like puzzle pieces to build your script
3. **Copy Code** - Click the "Copy Code" button to get your Luau script
4. **Paste into Roblox Studio** - Open Roblox Studio, paste the code into a Script object, and watch it work!

---

## 📦 Block Categories

### 1. 🎮 Events (Yellow)
The starting point for all your scripts!
- **When game starts** - Run code when the game begins
- **When part touched** - Detect when a player touches a part
- **When player joins** - Execute code when a player enters the game
- **When button clicked** - Respond to ClickDetector interactions

### 2. 🧱 Parts (Green)
Create and manipulate objects in your game!
- **Create new part** - Spawn parts into the workspace
- **Set position** - Move parts to specific locations
- **Set size** - Change part dimensions
- **Set color** - Make colorful objects
- **Set transparency** - Make parts invisible or semi-transparent
- **Delete part** - Remove parts from the game
- **Set parent** - Organize parts in the hierarchy

### 3. 👤 Player (Blue)
Control player properties and actions!
- **Get player** - Reference the player who triggered an event
- **Set walk speed** - Make players run faster or slower
- **Set health** - Change player health
- **Set jump power** - Control how high players can jump
- **Teleport player** - Move players to different positions

### 4. 🔄 Control (Orange)
Add logic and timing to your scripts!
- **Wait** - Pause execution for a specified time
- **If/then/else** - Make decisions in your code
- **Repeat** - Loop a specific number of times
- **Forever loop** - Run code continuously
- **While loop** - Loop while a condition is true

### 5. 🔢 Math (Light Green)
Work with numbers and calculations!
- **Numbers** - Use numeric values
- **Math operations** - Add, subtract, multiply, divide
- **Random numbers** - Generate random values
- **Comparisons** - Compare numbers (greater than, less than, equal)

### 6. 📝 Variables (Red)
Store and manage data in your scripts!
- **Set variable** - Create or update a variable
- **Change variable** - Modify variable values
- **Get variable** - Retrieve stored values

### 7. 💬 Text (Purple)
Display messages and work with strings!
- **Print message** - Output text to the console
- **Text values** - Create text strings
- **Join text** - Combine multiple text strings

### 8. 🎨 Effects (Pink)
Add visual pizzazz to your game!
- **Add fire effect** - Make objects burn with flames
- **Add sparkles** - Create magical sparkle effects
- **Create tween** - Smoothly animate part properties

---

## 🎓 Example Projects

### 1. 💨 Disappearing Block
Make a block vanish when a player touches it!

**Blocks needed:**
- When part touched (Events)
- Wait (Control)
- Delete part (Parts)

**What it does:** When a player steps on the part, it waits 1 second and then disappears!

---

### 2. ⚡ Speed Boost
Give players super speed when they join!

**Blocks needed:**
- When player joins (Events)
- Get player (Player)
- Set walk speed to 50 (Player)

**What it does:** New players automatically get super speed when they enter the game!

---

### 3. 🌈 Rainbow Part
Create a part that continuously changes colors!

**Blocks needed:**
- When game starts (Events)
- Forever loop (Control)
- Set color to random (Parts)
- Wait 0.5 seconds (Control)

**What it does:** A part cycles through random colors every half second, creating a mesmerizing rainbow effect!

---

## 🛠️ Tech Stack

**Backend:**
- Python 3.8+
- Flask - Lightweight web framework

**Frontend:**
- HTML5 - Structure and content
- CSS3 - Styling and animations
- JavaScript - Dynamic interactions
- Google Blockly - Visual block programming framework

**Features:**
- Real-time Luau code generation
- Scratch-style drag-and-drop interface
- Responsive design for mobile and desktop
- Intuitive color-coded categories

---

## 🎯 Perfect For

- 👶 **Kids learning Roblox scripting** - Visual blocks make coding fun and accessible
- 👨‍🏫 **Teachers teaching game development** - Easy to demonstrate coding concepts
- 👪 **Parents helping kids** - No coding experience required to get started
- 🎮 **Scratch users transitioning to Roblox** - Familiar interface with Roblox power
- 🆕 **Beginners who don't know Lua** - Learn by doing with instant visual feedback

---

## 📚 Tutorial: Making Your First Script

### Step-by-Step: Create a Disappearing Block

1. **Open LuauBloc** in your web browser
2. **Find the Events category** (yellow blocks on the left)
3. **Drag "When part touched"** to the workspace
4. **Go to the Control category** (orange blocks)
5. **Drag "Wait"** and snap it under the Events block
6. **Change the wait time** to 1 second
7. **Go to the Parts category** (green blocks)
8. **Drag "Delete part"** and snap it under the Wait block
9. **Click "Copy Code"** to copy your Luau script
10. **Open Roblox Studio**
11. **Create a part** in the workspace
12. **Add a Script** to the part (right-click → Insert Object → Script)
13. **Paste your code** into the Script
14. **Test your game** - step on the part and watch it disappear!

🎉 **Congratulations!** You've created your first Roblox script with blocks!

---

## 🤝 Contributing

We welcome contributions from the community! Here's how you can help:

- 🐛 **Report bugs** - Found an issue? Let us know in the [Issues](https://github.com/nathangosselin339-web/luaubloc/issues) section
- 💡 **Suggest new blocks** - Have ideas for blocks we should add? Share them!
- 📖 **Improve documentation** - Help make our docs even better
- 🔧 **Submit Pull Requests** - Code contributions are always welcome!

To contribute:
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📖 Learn More

- [Roblox Developer Hub](https://create.roblox.com/docs) - Official Roblox documentation
- [Luau Language](https://luau-lang.org/) - Learn about Luau syntax and features
- [Roblox Studio](https://www.roblox.com/create) - Download Roblox Studio to test your scripts

---

## 🗺️ Roadmap

### Version 1.0 (Current)
- ✅ 8 block categories
- ✅ 40+ unique blocks
- ✅ Real-time Luau code generation
- ✅ Mobile-responsive interface
- ✅ Scratch-style drag-and-drop

### Version 1.1 (Coming Soon)
- 🔜 More event types (key presses, mouse events)
- 🔜 GUI blocks (buttons, text labels, frames)
- 🔜 DataStore blocks for saving data
- 🔜 Pre-made script templates
- 🔜 Code export to file

### Version 2.0 (Future)
- 💭 Team collaboration features
- 💭 Advanced tweening and animations
- 💭 Custom block creator
- 💭 Save and load projects
- 💭 Syntax highlighting in code view
- 💭 Block search functionality

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

**MIT License** - Free to use, modify, and distribute. Credit to Roblox for creating Luau and the Roblox platform!

---

## 📸 Screenshots

### Main Interface
*Screenshot coming soon - Visual block programming interface*

### Example Projects
*Screenshot coming soon - Sample scripts built with blocks*

### Generated Code
*Screenshot coming soon - Real-time Luau code output*

### Roblox Studio Integration
*Screenshot coming soon - Using generated code in Roblox Studio*

---

## 💬 Community

- 💬 [Discussions](https://github.com/nathangosselin339-web/luaubloc/discussions) - Ask questions and share ideas
- 🐛 [Issues](https://github.com/nathangosselin339-web/luaubloc/issues) - Report bugs and request features
- 🎮 **Share your games!** - Made something cool? Let us know!

---

<div align="center">

**Made with ❤️ for the Roblox community**

⭐ **Star this repo** if you find it helpful! ⭐

**Happy Coding! 🚀**

</div>
