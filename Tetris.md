Room: https://tryhackme.com/room/hfb1thegame

This room is a fantastic introduction to **Game Hacking** and **Reverse Engineering**. Instead of the usual web exploits or network pivots, we’re diving into a compiled Godot engine executable to manipulate game logic and bypass the grind.

### Phase 1: Identifying the Engine

Upon downloading the challenge files and unzipping them, the first thing you’ll notice is `Tetrix.exe` and the distinctive **Godot Engine** icon. Godot games package their assets and logic into a `.pck` file or embed them within the `.exe`.
![[Pasted image 20260423194317.png]]
To get the flag, we need to see how the game handles scoring. To do this, we need a specific toolkit:

- **Godot Engine:** The native editor to read and run the code. (https://godotengine.org/download/windows/)
- **GDRE Tools:** A specialized decompiler for recovering Godot projects from compiled binaries. {https://github.com/GDRETools/gdsdecomp/releases/tag/v1.00-beta.3} 
### Phase 2: Decompiling the Binary

Since we can't read the source code of an `.exe` directly, we use **GDRE Tools** to "unpack" the project.

1. Launch `gdre_tools.exe`.
    
2. Navigate to **RE Tools** > **Recover Project**.
    
3. Select the `Tetrix.exe` file.
    
4. The tool will extract the source files and scripts into a folder (usually on your Desktop). You now have the raw `.gd` (GDScript) files and the project structure.
### Phase 3: Modifying the Logic

Now that we have the source, we can change the rules of the game.

1. Open the **Godot Engine** and **Import** the recovered `Tetrix` project.
    
2. In the FileSystem dock, locate `GUI.gd`. This script manages the interface and the game's reward logic.
    ![[Pasted image 20260423195010.png]]
3. **The Find:** Look for a conditional statement that checks if the score has reached a massive number:
    
    > `if score >= 999999:`
    
4. **The Hack:** Instead of playing Tetris for hours, change that value to `0`. This tells the game to trigger the "win" condition immediately upon starting.
    
    > `if score >= 0:`
    
    ![[Pasted image 20260423195043.png]]
    
5. **Save** the script (`Ctrl + S`).

### Phase 4: Executing and Capturing

With the logic modified, we don't even need to recompile the game; we can run it directly from the editor.

1. Click the **Play** button (top right corner of the Godot editor).
    
2. The game will launch. Because your score is either 0 or increases instantly, the condition we modified is met immediately.
    ![[Pasted image 20260423195317.png]]
    
3. Look at the GUI—usually located near the "Quit" button—and the **Flag** will be displayed in plain sight.
