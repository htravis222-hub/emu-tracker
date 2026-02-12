# COMPLETE STEP-BY-STEP GUIDE: Transitioning EMU Baseball Tracker to Claude Code

**Created:** February 11, 2026  
**Purpose:** Extremely detailed instructions for seamless project transition

---

## 🎯 WHAT YOU'RE ABOUT TO DO

You're moving this project from Claude.ai chat to Claude Code so you can:
- Edit the HTML file directly in your code editor
- Make changes faster with Claude's help
- Have better version control
- Test changes immediately in your browser
- Continue development more efficiently

---

## 📦 PART 1: DOWNLOAD YOUR FILES (Do This First!)

### Step 1.1: Download the Main Application File
1. In this chat, scroll up and find the file link: `emu-game-tracker-updated.html`
2. Click the download button (⬇️ icon) next to the filename
3. Your browser will download it (probably to your Downloads folder)
4. **Important:** Note where it saved! (Usually `C:\Users\YourName\Downloads` on Windows or `~/Downloads` on Mac)

### Step 1.2: Download the Memory Document
1. In this chat, find the file link: `EMU_BASEBALL_TRACKER_PROJECT_MEMORY.md`
2. Click the download button (⬇️ icon)
3. It will save to the same Downloads folder

### Step 1.3: Verify You Have Both Files
Open your Downloads folder and confirm you see:
- ✅ `emu-game-tracker-updated.html` (should be ~400-500 KB)
- ✅ `EMU_BASEBALL_TRACKER_PROJECT_MEMORY.md` (should be ~50-60 KB)

---

## 💻 PART 2: INSTALL CLAUDE CODE (If You Haven't Already)

### Step 2.1: Check If You Have Claude Code
1. Open your terminal/command prompt:
   - **Windows:** Press `Win + R`, type `cmd`, press Enter
   - **Mac:** Press `Cmd + Space`, type `terminal`, press Enter
2. Type: `claude-code --version`
3. If you see a version number → **Skip to Part 3**
4. If you see "command not found" → **Continue below**

### Step 2.2: Install Claude Code
1. Go to: https://claude.ai/download (or wherever Anthropic hosts Claude Code downloads)
2. Download the installer for your operating system:
   - **Windows:** `claude-code-setup.exe`
   - **Mac:** `claude-code.dmg`
   - **Linux:** `claude-code.deb` or `.AppImage`
3. Run the installer
4. Follow the installation prompts (just click "Next" through everything)
5. Restart your terminal/command prompt after installation

### Step 2.3: Verify Installation
1. Open a NEW terminal window
2. Type: `claude-code --version`
3. You should see something like: `Claude Code v1.2.3`
4. If not, try closing ALL terminal windows and opening a fresh one

---

## 📁 PART 3: CREATE YOUR PROJECT FOLDER

### Step 3.1: Choose a Location
Decide where you want your project. Good options:
- **Windows:** `C:\Users\YourName\Projects\`
- **Mac:** `~/Projects/`
- **Or anywhere else you like!**

### Step 3.2: Create the Folder
**Option A - Using File Explorer/Finder:**
1. Navigate to your chosen location
2. Right-click → New Folder
3. Name it: `emu-baseball-tracker`

**Option B - Using Terminal (Recommended):**
```bash
# Windows
cd C:\Users\YourName\Projects
mkdir emu-baseball-tracker
cd emu-baseball-tracker

# Mac/Linux
cd ~/Projects
mkdir emu-baseball-tracker
cd emu-baseball-tracker
```

### Step 3.3: Verify You're in the Right Place
In terminal, type: `pwd` (Mac/Linux) or `cd` (Windows)
You should see something like:
```
C:\Users\YourName\Projects\emu-baseball-tracker
```
or
```
/Users/YourName/Projects/emu-baseball-tracker
```

---

## 📋 PART 4: MOVE YOUR FILES TO THE PROJECT FOLDER

### Step 4.1: Copy the HTML File
**Option A - Using File Explorer/Finder:**
1. Open your Downloads folder
2. Find `emu-game-tracker-updated.html`
3. Right-click → Copy (or Cmd+C on Mac)
4. Navigate to your project folder: `emu-baseball-tracker`
5. Right-click → Paste (or Cmd+V on Mac)

**Option B - Using Terminal:**
```bash
# Windows
copy "C:\Users\YourName\Downloads\emu-game-tracker-updated.html" .

# Mac/Linux
cp ~/Downloads/emu-game-tracker-updated.html .
```

### Step 4.2: Copy the Memory Document
**Same process for the .md file:**

**Option A - File Explorer/Finder:**
1. Copy `EMU_BASEBALL_TRACKER_PROJECT_MEMORY.md` from Downloads
2. Paste into your `emu-baseball-tracker` folder

**Option B - Terminal:**
```bash
# Windows
copy "C:\Users\YourName\Downloads\EMU_BASEBALL_TRACKER_PROJECT_MEMORY.md" .

# Mac/Linux
cp ~/Downloads/EMU_BASEBALL_TRACKER_PROJECT_MEMORY.md .
```

### Step 4.3: Verify Both Files Are There
In terminal, type: `ls` (Mac/Linux) or `dir` (Windows)

You should see:
```
emu-game-tracker-updated.html
EMU_BASEBALL_TRACKER_PROJECT_MEMORY.md
```

✅ **CHECKPOINT:** You now have a project folder with both files!

---

## 🚀 PART 5: START CLAUDE CODE

### Step 5.1: Launch Claude Code
Make sure you're still in your project folder in terminal, then:

```bash
claude-code .
```

The `.` means "open Claude Code in the current folder"

### Step 5.2: What Should Happen
1. Claude Code application window opens
2. You see your project folder in the sidebar:
   ```
   📁 emu-baseball-tracker
   ├── 📄 emu-game-tracker-updated.html
   └── 📄 EMU_BASEBALL_TRACKER_PROJECT_MEMORY.md
   ```
3. There's a chat interface (probably on the right side)
4. There's a file editor (probably in the center)

### Step 5.3: If Claude Code Doesn't Open
**Troubleshooting:**
1. Check you typed the command correctly (note the period!)
2. Try: `claude-code` (without the period), then File → Open Folder → select `emu-baseball-tracker`
3. Make sure you installed Claude Code correctly (see Part 2)
4. Try restarting your computer

---

## 💬 PART 6: ATTACH THE MEMORY DOCUMENT

### Step 6.1: Reference the Memory Doc
In the Claude Code chat interface, type:

```
@EMU_BASEBALL_TRACKER_PROJECT_MEMORY.md
```

As you type `@`, you should see a dropdown menu appear with file suggestions.

### Step 6.2: Verify Attachment
After typing the `@` command:
1. You should see the filename appear as a "chip" or tag
2. It might have a different color or icon to show it's attached
3. The file content is now available to Claude

### Step 6.3: Test the Context
Send this message:

```
@EMU_BASEBALL_TRACKER_PROJECT_MEMORY.md 

Hi! I'm transitioning this project from Claude.ai to Claude Code. 
Can you confirm you've read the project memory document and 
summarize what this application does?
```

### Step 6.4: Expected Response
Claude Code should respond with something like:
- "Yes, I've read the memory document..."
- Summary of the EMU Baseball Game Tracker
- Mention of key features (pitch tracking, dashboards, sabermetrics)
- Recognition of recent fixes (count logic, pitcher selection, etc.)

✅ **CHECKPOINT:** Claude Code now understands your project!

---

## 🔧 PART 7: YOUR FIRST CHANGE (Testing the Workflow)

Let's make a tiny, harmless change to verify everything works.

### Step 7.1: Ask for a Simple Change
In Claude Code chat, type:

```
@EMU_BASEBALL_TRACKER_PROJECT_MEMORY.md 

I want to add a comment at the top of the HTML file that says:
"EMU Baseball Tracker - Last Updated: February 11, 2026"

Please show me how to add this.
```

### Step 7.2: Claude Will Respond
Claude Code should:
1. Show you the exact code to add
2. Tell you where to add it (probably around line 2-3)
3. Maybe even offer to make the change for you

### Step 7.3: Make the Change
**If Claude Code offers to make the change:**
- Click "Apply" or "Accept" button
- The file will update automatically

**If you need to do it manually:**
1. Click on `emu-game-tracker-updated.html` in the sidebar
2. The file opens in the editor
3. Use `Ctrl+F` (or `Cmd+F`) to find `<html>` at the top
4. Add the comment line Claude suggested
5. Save the file (`Ctrl+S` or `Cmd+S`)

### Step 7.4: Verify the Change
1. Look at the file in the editor
2. The comment should be there at the top
3. File should be saved (no asterisk `*` next to filename)

✅ **CHECKPOINT:** You've successfully made your first change!

---

## 🌐 PART 8: TEST IN YOUR BROWSER

### Step 8.1: Open the File in Browser
**Option A - Double-click:**
1. In your file explorer, navigate to `emu-baseball-tracker` folder
2. Double-click `emu-game-tracker-updated.html`
3. It opens in your default browser

**Option B - Drag and drop:**
1. Open your browser (Chrome, Firefox, etc.)
2. Drag `emu-game-tracker-updated.html` from your folder
3. Drop it into the browser window

### Step 8.2: Verify It Works
1. The app should load completely
2. You should see the main navigation (My Roster, Opponents, Schedule, etc.)
3. All tabs should be clickable
4. No error messages in the browser console (F12 → Console tab)

### Step 8.3: Check Your Comment (Optional)
1. In the browser, right-click → "View Page Source"
2. You should see your comment at the top of the HTML
3. This confirms your changes are being saved correctly

✅ **CHECKPOINT:** The app works in your browser!

---

## 🎨 PART 9: MAKING REAL CHANGES (Examples)

Now you're ready to make actual improvements! Here are examples:

### Example 1: Add a New Column to a Dashboard

**Your message to Claude Code:**
```
@EMU_BASEBALL_TRACKER_PROJECT_MEMORY.md 

I want to add a "Ground Ball %" column to the Season Stats 
hitter dashboard. This should calculate:
GB% = (Ground balls / Balls in play) × 100

The ground ball count should come from PAs with code 'GO' 
(ground out). Can you help me add this?
```

**Claude will:**
1. Find the `buildHitterTable` function
2. Add the calculation logic
3. Add the column header
4. Add the data cell
5. Show you the exact changes

**You:**
- Review the changes
- Click "Apply" if it looks good
- Save the file
- Refresh browser to see the new column

### Example 2: Fix a Bug

**Your message:**
```
@EMU_BASEBALL_TRACKER_PROJECT_MEMORY.md 

When I log a PA with a runner on 2nd and the result is a 
single (1B), the runner is going to home automatically. 
But sometimes the runner only goes to 3rd. How can I fix this?
```

**Claude will:**
1. Reference the "advanceRunners" function (around line 6200)
2. Explain the current auto-advance logic
3. Suggest making it manual or adding a prompt
4. Show you the code changes needed

### Example 3: Add a New Feature

**Your message:**
```
@EMU_BASEBALL_TRACKER_PROJECT_MEMORY.md 

I want to add a "Pitch Mix" tab to the pitcher dashboard 
that shows the percentage breakdown of pitch types (FB, SL, CH, etc.) 
for each pitcher. How would we implement this?
```

**Claude will:**
1. Reference the pitcher dashboard structure
2. Suggest adding a new view mode option
3. Create a `buildPitchMixTable` function
4. Show how to extract pitch types from paSequence
5. Provide the complete implementation

---

## 🔄 PART 10: ONGOING WORKFLOW

Your typical development session will look like this:

### Daily Workflow
```
1. Open terminal → cd to project folder
   cd ~/Projects/emu-baseball-tracker

2. Start Claude Code
   claude-code .

3. Make your request with memory doc attached
   @EMU_BASEBALL_TRACKER_PROJECT_MEMORY.md 
   [Your request here]

4. Review Claude's suggestions

5. Apply changes (automatically or manually)

6. Save file (Ctrl+S or Cmd+S)

7. Refresh browser to test
   (If you kept the browser tab open, just hit F5)

8. Repeat steps 3-7 as needed

9. When done, close Claude Code
```

---

## 💾 PART 11: SAVING YOUR WORK

### Important: Your Data is Separate!
- **The HTML file** = the application code
- **Your game data** = stored in browser's localStorage
- They are SEPARATE!

### Backing Up Your Code
After making changes:

**Option 1 - Simple File Backup:**
```bash
# Make a backup copy
cp emu-game-tracker-updated.html emu-game-tracker-backup-feb11.html
```

**Option 2 - Use Git (Recommended):**
```bash
# First time setup
git init
git add .
git commit -m "Initial commit - working version"

# After making changes
git add emu-game-tracker-updated.html
git commit -m "Added GB% column to hitter dashboard"
```

### Backing Up Your Game Data
Your actual game data (rosters, games, stats) is in browser localStorage:

1. Open the app in browser
2. Click "Export Data" button
3. Save the JSON file somewhere safe
4. Name it with a date: `emu-data-backup-2026-02-11.json`

Do this regularly! Your code and data are separate.

---

## 🆘 PART 12: TROUBLESHOOTING GUIDE

### Problem: Claude Code won't start
**Solutions:**
1. Make sure it's installed: `claude-code --version`
2. Try full path: `C:\Program Files\Claude Code\claude-code.exe` (Windows)
3. Reinstall Claude Code
4. Check Anthropic's documentation

### Problem: Memory document won't attach
**Solutions:**
1. Make sure filename is EXACT: `EMU_BASEBALL_TRACKER_PROJECT_MEMORY.md`
2. Try typing the full path: `@/full/path/to/EMU_BASEBALL_TRACKER_PROJECT_MEMORY.md`
3. Try opening the file first in editor, then attach
4. Restart Claude Code

### Problem: Changes don't appear in browser
**Solutions:**
1. Make sure you SAVED the file (Ctrl+S)
2. Do a "hard refresh" in browser:
   - **Windows:** Ctrl + Shift + R
   - **Mac:** Cmd + Shift + R
3. Clear browser cache
4. Close and reopen browser tab
5. Make sure you're editing the RIGHT file (check the path)

### Problem: App shows errors in browser
**Solutions:**
1. Press F12 to open browser console
2. Look for error messages (usually in red)
3. Copy the error message
4. Ask Claude Code: "I'm getting this error: [paste error]. What's wrong?"

### Problem: Lost my data
**Solutions:**
1. Check if you have an export backup (JSON file)
2. If yes: Open app → Import Data → select backup file
3. If no: Data might still be in localStorage if you're using the same browser
4. Prevention: Export your data regularly!

### Problem: Claude doesn't understand context
**Solutions:**
1. Make sure you attached the memory doc: `@EMU_BASEBALL_TRACKER_PROJECT_MEMORY.md`
2. Reference specific sections: "Looking at the PA Sequence Record section..."
3. Provide more details about what you're trying to do
4. Show Claude the current code snippet you're working with

---

## 📚 PART 13: USEFUL COMMANDS REFERENCE

### Terminal Commands
```bash
# Navigate to project
cd ~/Projects/emu-baseball-tracker

# Start Claude Code
claude-code .

# List files
ls                    # Mac/Linux
dir                   # Windows

# Copy files
cp source dest        # Mac/Linux
copy source dest      # Windows

# Create folder
mkdir foldername

# Show current directory
pwd                   # Mac/Linux
cd                    # Windows
```

### Claude Code Chat Commands
```
# Attach memory document
@EMU_BASEBALL_TRACKER_PROJECT_MEMORY.md

# Reference specific file
@emu-game-tracker-updated.html

# Reference specific line numbers
@emu-game-tracker-updated.html:2500-2600
```

### Browser Shortcuts
```
F5                     # Refresh page
Ctrl+Shift+R          # Hard refresh (ignore cache) - Windows
Cmd+Shift+R           # Hard refresh (ignore cache) - Mac
F12                   # Open developer console
Ctrl+U                # View page source
Ctrl+F                # Find in page
```

---

## 🎯 PART 14: WHAT TO DO NEXT

### Immediate Next Steps (Right Now)
1. ✅ Download both files (Part 1)
2. ✅ Install Claude Code if needed (Part 2)
3. ✅ Create project folder and move files (Parts 3-4)
4. ✅ Start Claude Code and attach memory (Parts 5-6)
5. ✅ Make a test change (Part 7)
6. ✅ Test in browser (Part 8)

### First Real Task (After Setup)
Choose ONE of these to practice:
- Add a simple column to an existing dashboard
- Fix a small UI issue (like button text or color)
- Add a comment or improve code documentation

### Building Your Skills
As you get comfortable:
1. **Week 1:** Make small changes (colors, text, simple calculations)
2. **Week 2:** Add new columns and modify existing tables
3. **Week 3:** Create new dashboard views
4. **Week 4:** Implement complex features

---

## 📞 PART 15: GETTING HELP

### From Claude Code
Just ask! Examples:
```
"I want to do X, but I'm not sure where to start"
"Can you explain how the count logic works?"
"What's the best way to add feature Y?"
"I'm getting error Z, what does it mean?"
```

### From Memory Document
Search for keywords:
- "count logic" → Find count calculation rules
- "paSequence" → Understand data structure
- "buildHitterTable" → Find dashboard code
- "wOBA" → See formula and calculation

### Resources
- This memory document (your bible!)
- Browser console (F12) for errors
- The working HTML file itself (read the code!)

---

## ✅ FINAL CHECKLIST

Before you start coding, make sure you have:

- [ ] Both files downloaded
- [ ] Claude Code installed and working
- [ ] Project folder created
- [ ] Files moved to project folder
- [ ] Claude Code opened in project folder
- [ ] Memory document attached and working
- [ ] Test change completed successfully
- [ ] App tested in browser and works
- [ ] Understand how to save changes
- [ ] Know how to backup your work

If ALL boxes are checked, you're ready to go! 🚀

---

## 🎉 YOU'RE READY!

You now have:
1. ✅ A complete, working baseball tracker application
2. ✅ Full project context via memory document
3. ✅ Claude Code set up and ready
4. ✅ Understanding of the workflow
5. ✅ All files organized and backed up

**Your Next Message to Claude Code:**
```
@EMU_BASEBALL_TRACKER_PROJECT_MEMORY.md 

I'm ready to start developing! Here's what I want to work on:
[Describe your first feature or fix]
```

Good luck with your development! 🎯⚾

---

**Questions? Issues? Stuck?**
Just ask Claude Code - reference this guide and the memory document, 
and Claude will help you through any problems!
