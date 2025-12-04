# Rock Paper Scissors Game

A simple, interactive Rock Paper Scissors game built with HTML, CSS, and JavaScript. Play against the computer and track your score with persistent storage.

## Features

- **Interactive Gameplay**: Click buttons to play rock, paper, or scissors
- **Score Tracking**: Your wins, losses, and ties are saved to local storage
- **Reset Function**: Clear your score anytime with the reset button
- **Responsive Design**: Clean and simple user interface

## Project Structure

```
rock-paper-scissorsproject/
├── 10-rock-paper-scissor.html    # Main HTML file
├── 10-rock-paper-scissor.css     # Styling
├── rock-paper-scissor.js         # Game logic
├── images/                       # Game icons (required)
│   ├── rock-emoji.png
│   ├── paper-emoji.png
│   └── scissors-emoji.png
└── README.md
```

## Images Setup

This game requires three emoji images in the `images/` folder. Follow these steps to set up the images:

### Required Image Files

1. **rock-emoji.png** - Rock emoji icon
2. **paper-emoji.png** - Paper emoji icon
3. **scissors-emoji.png** - Scissors emoji icon

### How to Add Images

1. Create an `images/` folder in the project root directory (if it doesn't exist)
2. Add the three PNG image files mentioned above to the `images/` folder
3. Ensure filenames match exactly as specified above (case-sensitive)

### Image Specifications

- **Format**: PNG
- **Recommended Size**: 80x80 to 150x150 pixels
- **Quality**: Clear, recognizable emoji images
- **Location**: `./images/` (relative to the HTML file)

### Example Sources for Images

- Download emoji images from:
  - Emojipedia (https://emojipedia.org/)
  - OpenMoji (https://openmoji.org/)
  - Twemoji (https://twemoji.twitter.com/)
  - Or create your own using an image editor

### Troubleshooting Missing Images

If images don't appear in the game:
1. Verify all three PNG files exist in the `images/` folder
2. Check that filenames are exactly: `rock-emoji.png`, `paper-emoji.png`, `scissors-emoji.png`
3. Ensure file extensions are `.png` (lowercase)
4. Open browser DevTools (F12) and check the Console tab for any error messages
5. Verify the relative path is correct if files are in a different location

## How to Use

1. Open `10-rock-paper-scissor.html` in a web browser
2. Click one of the three emoji buttons to make your move:
   - **Rock**: Win against scissors
   - **Paper**: Win against rock
   - **Scissors**: Win against paper
3. The computer will randomly choose its move
4. Your score will automatically save to browser local storage
5. Click **Reset Score** to clear your score and start over

## Game Rules

- Rock beats Scissors
- Scissors beats Paper
- Paper beats Rock
- Same choice = Tie

## Technical Details

- **Storage**: Scores are saved using browser `localStorage`
- **Browser Compatibility**: Works on all modern browsers supporting localStorage
- **No Dependencies**: Pure vanilla JavaScript, HTML, and CSS

## Files Description

- **10-rock-paper-scissor.html**: Contains the game interface with buttons and score display
- **10-rock-paper-scissor.css**: Handles styling and layout
- **rock-paper-scissor.js**: Contains the game logic and score management
- **images/**: Folder containing the three emoji images used as button icons

## License

Feel free to use and modify this project as needed.
