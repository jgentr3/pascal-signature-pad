# Quick Start Guide: Pascal Signature Pad with Claude Code

## Prerequisites

### Required Software

1. **Visual Studio Code**
   - Your favorite IDE (already installed ✓)
   - Ensure you have the integrated terminal configured

2. **Lazarus IDE** (Free Pascal Compiler)
   - Download from: https://www.lazarus-ide.org/
   - Recommended: Latest stable version (3.x or higher)
   - Install with all default components

3. **Claude Code CLI**
   - Ensure Claude Code is installed and configured
   - Verify installation in VS Code terminal: `claude-code --version`

4. **Git** (Optional but recommended)
   - Download from: https://git-scm.com/download/win
   - For version control and code management

### VS Code Extensions (Recommended)

Install these extensions in VS Code for better Pascal development:

1. **OmniPascal** or **Pascal** - Syntax highlighting for Pascal
2. **Error Lens** - Inline error display
3. **Better Comments** - Enhanced comment highlighting

To install, press `Ctrl+Shift+X` in VS Code and search for the extension names.

### Environment Setup (Windows 11)

Open VS Code and launch the integrated terminal (`Ctrl+` ` or View → Terminal`).

Verify installations:

```powershell
# Check Lazarus installation
Get-Command lazarus

# Check Free Pascal Compiler
fpc -iV

# Check Claude Code
claude-code --version

# Check Git (optional)
git --version
```

## Step 1: Create Project Directory and VS Code Workspace

### 1.1 Open VS Code and Create Project

1. Open VS Code
2. Press `Ctrl+Shift+P` to open Command Palette
3. Type "Terminal: Create New Integrated Terminal" or press `Ctrl+` `
4. In the terminal, create your project:

```powershell
# Create project directory
mkdir C:\Projects\signature-pad-pascal
cd C:\Projects\signature-pad-pascal

# Open this folder in VS Code
code .
```

This will open a new VS Code window with your project folder.

### 1.2 Create Project Structure

In the VS Code integrated terminal (`Ctrl+` `):

```powershell
# Create subdirectories
mkdir src
mkdir examples
mkdir tests
mkdir docs
mkdir bin

# Initialize git (optional)
git init
```

### 1.3 Configure VS Code Workspace

Create a workspace settings file for better Pascal development:

Press `Ctrl+Shift+P` → "Preferences: Open Workspace Settings (JSON)"

Or create `.vscode/settings.json` manually:

```json
{
  "files.associations": {
    "*.pas": "pascal",
    "*.pp": "pascal",
    "*.lpr": "pascal",
    "*.lfm": "xml"
  },
  "editor.tabSize": 2,
  "editor.insertSpaces": true,
  "terminal.integrated.defaultProfile.windows": "PowerShell"
}
```

### 1.4 Create .gitignore (if using Git)

In VS Code, create a new file `.gitignore`:

```
# Lazarus/Delphi
*.compiled
*.bak
*.ppu
*.o
*.or
*.a
*.res
*.lps
lib/
backup/
*.exe
*.dll
*.so

# VS Code
.vscode/*
!.vscode/settings.json
!.vscode/tasks.json

# OS
Thumbs.db
.DS_Store
```

## Step 2: Initial Project Setup with Claude Code

### 2.1 Create the Lazarus Project

In VS Code, open the integrated terminal (`Ctrl+` `) and navigate to examples:

```powershell
cd examples
```

Use Claude Code to create the initial project structure:

```powershell
claude-code "Create a new Lazarus GUI application project named 'SignaturePadDemo'. The project should have a main form with a large panel in the center for drawing, and three buttons at the bottom: 'Clear', 'Save', and 'Load'. Create the .lpr, .lpi, and main form files (.pas and .lfm)."
```

### 2.2 Review Generated Files in VS Code

Claude Code should create:
- `SignaturePadDemo.lpr` - Main project file
- `SignaturePadDemo.lpi` - Lazarus project information
- `MainForm.pas` - Main form unit
- `MainForm.lfm` - Form layout

These files will appear in VS Code's Explorer panel (`Ctrl+Shift+E`). Click on them to review.

### 2.3 Open in Lazarus for Visual Design

While you can edit Pascal code in VS Code, you'll want Lazarus for visual form design:

In VS Code terminal:

```powershell
# Open the project in Lazarus
lazarus SignaturePadDemo.lpi
```

**Pro Tip**: Keep both VS Code and Lazarus open:
- Use **VS Code** for code editing (better syntax highlighting, your familiar environment)
- Use **Lazarus** for form design and compilation
- Claude Code in VS Code terminal for AI assistance

### 2.4 VS Code Multi-Terminal Setup

Set up multiple terminals for efficient workflow:

1. Press `Ctrl+Shift+` ` to create a new terminal
2. Name terminals by clicking the dropdown in terminal panel:
   - Terminal 1: "Claude Code"
   - Terminal 2: "Build/Run"
   - Terminal 3: "Git"

Switch between terminals with `Ctrl+PageUp/PageDown`

## Step 3: Create the Core Component

### 3.1 Create SignaturePad Unit

In VS Code, switch to your "Claude Code" terminal and navigate to src:

```powershell
cd ..\src
```

Use Claude Code to create the component:

```powershell
claude-code "Create a Pascal unit file named 'SignaturePad.pas' that implements a TSignaturePad component. The component should:
1. Inherit from TCustomControl
2. Have properties: PenColor (TColor), PenWidth (Integer), BackgroundColor (TColor)
3. Track mouse down, move, and up events to draw lines
4. Store stroke data as a list of points
5. Implement a Clear method
6. Use double-buffering to prevent flicker
7. Include proper initialization and cleanup

Target: Lazarus/Free Pascal compatibility"
```

### 3.2 Review and Understand the Code

The file `SignaturePad.pas` will appear in VS Code's Explorer. Click to open it.

**VS Code Tip**: Use `Ctrl+Shift+O` to see the outline/structure of the Pascal file (classes, methods, etc.)

Claude Code will generate something like this structure:

```pascal
unit SignaturePad;

{$mode objfpc}{$H+}

interface

uses
  Classes, SysUtils, Controls, Graphics, LCLType, ExtCtrls, Types;

type
  TSignaturePoint = record
    X, Y: Integer;
  end;

  TStroke = class
  private
    FPoints: TList;
  public
    constructor Create;
    destructor Destroy; override;
    procedure AddPoint(X, Y: Integer);
    property Points: TList read FPoints;
  end;

  TSignaturePad = class(TCustomControl)
  private
    FStrokes: TList;
    FCurrentStroke: TStroke;
    FPenColor: TColor;
    FPenWidth: Integer;
    FBackgroundColor: TColor;
    FDrawing: Boolean;
    FBuffer: TBitmap;
    procedure SetPenColor(AValue: TColor);
    procedure SetPenWidth(AValue: Integer);
    procedure SetBackgroundColor(AValue: TColor);
    procedure DrawStrokeToBuffer(AStroke: TStroke);
    procedure RedrawBuffer;
  protected
    procedure Paint; override;
    procedure MouseDown(Button: TMouseButton; Shift: TShiftState; X, Y: Integer); override;
    procedure MouseMove(Shift: TShiftState; X, Y: Integer); override;
    procedure MouseUp(Button: TMouseButton; Shift: TShiftState; X, Y: Integer); override;
    procedure Resize; override;
  public
    constructor Create(AOwner: TComponent); override;
    destructor Destroy; override;
    procedure Clear;
    function IsEmpty: Boolean;
  published
    property PenColor: TColor read FPenColor write SetPenColor default clBlack;
    property PenWidth: Integer read FPenWidth write SetPenWidth default 2;
    property BackgroundColor: TColor read FBackgroundColor write SetBackgroundColor default clWhite;
  end;

implementation

// Implementation details...

end.
```

## Step 4: Integrate Component with Demo Application

### 4.1 Add Component to Main Form

In VS Code terminal (Claude Code terminal):

```powershell
cd ..\examples
```

Ask Claude Code to integrate:

```powershell
claude-code "Modify MainForm.pas to:
1. Add the SignaturePad unit to the uses clause (add '../src' to the search path)
2. Replace the Panel with our TSignaturePad component
3. Wire up the Clear button to call SignaturePad.Clear
4. Add initial implementation for Save and Load buttons (we'll enhance these later)
5. Set appropriate properties for the signature pad (size, colors, pen width)"
```

### 4.2 Open and Edit in VS Code

The modified `MainForm.pas` will open in VS Code. Review the changes:

**VS Code Navigation Tips**:
- `Ctrl+G` - Go to line number
- `Ctrl+F` - Find in file
- `Ctrl+Shift+F` - Find across all files
- `F12` - Go to definition
- `Alt+Left/Right` - Navigate backward/forward

### 4.3 Update the Form Layout

If needed, ask Claude Code to help with the .lfm file:

```powershell
claude-code "Update MainForm.lfm to properly layout the signature pad component and buttons"
```

**Note**: You can view .lfm files in VS Code as XML for syntax highlighting (already configured in workspace settings).

## Step 5: Build and Test

### 5.1 Compile the Project

**Option A: From Lazarus IDE**
1. In Lazarus, press `F9` or click "Run" → "Run"

**Option B: From VS Code Terminal (Recommended)**

Switch to your "Build/Run" terminal in VS Code:

```powershell
cd C:\Projects\signature-pad-pascal\examples
lazbuild SignaturePadDemo.lpi
```

If successful, run the compiled executable:

```powershell
.\SignaturePadDemo.exe
```

**Pro Tip**: Create a VS Code task for building. Press `Ctrl+Shift+P` → "Tasks: Configure Task" and add:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Build Lazarus Project",
      "type": "shell",
      "command": "lazbuild",
      "args": ["${workspaceFolder}\\examples\\SignaturePadDemo.lpi"],
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "presentation": {
        "reveal": "always",
        "panel": "new"
      },
      "problemMatcher": []
    }
  ]
}
```

Now you can build with `Ctrl+Shift+B`!

### 5.2 Test Basic Functionality

Run the application and test:
- ✅ Draw with mouse - should see smooth lines
- ✅ Click Clear - should erase the canvas
- ✅ Draw multiple strokes
- ✅ Verify no flickering during drawing

### 5.3 Debug Common Issues

If you encounter errors:

**In VS Code terminal (Claude Code)**:
```powershell
claude-code "I'm getting error: [paste error message]. Fix the issue in SignaturePad.pas"
```

**View compiler output**: 
- In VS Code, the Problems panel (`Ctrl+Shift+M`) will show issues if you've set up the build task
- Or review terminal output from lazbuild command

**Common Issues**:

1. **Path not found for SignaturePad unit**
   ```powershell
   claude-code "Fix the unit search path in SignaturePadDemo.lpi to include the ../src directory"
   ```

2. **Component registration errors**
   - Make sure you're not trying to install the component yet, just use it in code

3. **Missing dependencies**
   - Ensure LCL is properly referenced in uses clauses

## Step 6: Add File Save/Load Functionality

### 6.1 Add Image Export

In VS Code "Claude Code" terminal:

```powershell
cd ..\src
```

```powershell
claude-code "Add a SaveToFile method to TSignaturePad that:
1. Takes a filename parameter
2. Creates a TBitmap with the current canvas size
3. Draws all strokes to the bitmap
4. Saves as PNG format
5. Includes error handling

Also add a LoadFromFile method to load and display PNG images."
```

**VS Code Tip**: After Claude Code generates the code, use `Ctrl+K Ctrl+0` to fold all code blocks, then expand only what you want to review.

### 6.2 Wire Up Save/Load Buttons

```powershell
cd ..\examples
```

```powershell
claude-code "Update MainForm.pas to:
1. Add file dialog components (TSaveDialog and TOpenDialog)
2. Implement the Save button click handler to prompt for filename and call SignaturePad.SaveToFile
3. Implement the Load button click handler to prompt for filename and call SignaturePad.LoadFromFile
4. Add appropriate file filters for PNG files"
```

### 6.3 Test Save/Load

**Build and run** (`Ctrl+Shift+B` if you set up the task, or from Lazarus):

1. Draw a signature
2. Click "Save" and save to `test_signature.png`
3. Click "Clear"
4. Click "Load" and load `test_signature.png`
5. Verify signature is restored

**View the saved image**: In VS Code, you can preview PNG files by clicking on them in the Explorer!

## Step 7: Add JSON Export (Optional Enhancement)

### 7.1 Create Data Serialization Unit

In VS Code "Claude Code" terminal:

```powershell
cd ..\src
```

```powershell
claude-code "Create a new unit SignatureData.pas that:
1. Defines methods to serialize TSignaturePad data to JSON format
2. Includes stroke data (points, color, width)
3. Includes canvas dimensions
4. Implements deserialization from JSON
5. Uses fpJSON unit for JSON handling"
```

### 7.2 Add JSON Export Methods

```powershell
claude-code "Add to SignaturePad.pas:
1. SaveToJSON method that exports signature data as JSON string
2. LoadFromJSON method that loads from JSON string
3. SaveJSONToFile method
4. LoadJSONFromFile method"
```

**VS Code JSON Preview**: After generating a JSON file, VS Code will syntax highlight it automatically. Use `Alt+Z` to toggle word wrap for long JSON lines.

### 7.3 Update UI with JSON Options

```powershell
cd ..\examples
```

```powershell
claude-code "Add two more buttons to MainForm: 'Export JSON' and 'Import JSON' with appropriate handlers"
```

## Step 8: Enhancements

### 8.1 Add Undo Feature

```powershell
claude-code "Add an Undo method to TSignaturePad that removes the last stroke, and add an Undo button to MainForm"
```

### 8.2 Add Property Panel

```powershell
claude-code "Add a panel to MainForm with:
1. Color picker for pen color
2. Spin edit for pen width (1-10)
3. These should update SignaturePad properties in real-time"
```

### 8.3 Improve Line Smoothing

```powershell
cd ..\src
```

```powershell
claude-code "Enhance TSignaturePad drawing to use Bezier curve smoothing for more natural-looking signatures. Implement curve fitting between points."
```

## Step 9: Package Your Component

### 9.1 Create Package File

In VS Code terminal:

```powershell
cd C:\Projects\signature-pad-pascal
```

```powershell
claude-code "Create a Lazarus package file (SignaturePadPackage.lpk) that includes SignaturePad.pas and can be installed in the Lazarus IDE component palette"
```

### 9.2 Install in Lazarus

In Lazarus IDE:
1. Go to "Package" → "Open Package File"
2. Select `SignaturePadPackage.lpk`
3. Click "Compile"
4. Click "Use" → "Install"
5. Restart Lazarus

Your component should now appear in the component palette!

## Step 10: Documentation and Distribution

### 10.1 Generate Documentation

In VS Code "Claude Code" terminal:

```powershell
claude-code "Create an API.md file documenting all public properties, methods, and events of TSignaturePad with usage examples"
```

### 10.2 Create README

```powershell
claude-code "Create a comprehensive README.md for the project including:
1. Project description
2. Features list
3. Installation instructions
4. Usage examples
5. Screenshots (placeholders)
6. License information"
```

**VS Code Markdown Preview**: Press `Ctrl+Shift+V` to preview your README.md with formatting!

### 10.3 Add Examples

```powershell
claude-code "Create a second example application in examples/AdvancedDemo that demonstrates:
1. Multiple signature pads on one form
2. Different pen colors for each pad
3. Export all signatures at once
4. Comparison view"
```

## VS Code Power User Tips

### Integrated Git in VS Code

Use the Source Control panel (`Ctrl+Shift+G`):
- Stage changes by clicking `+`
- Commit with `Ctrl+Enter`
- View diffs inline
- Push/pull with sync button

### Search Across Project

`Ctrl+Shift+F` to search all files:
- Useful for finding where a method is called
- Can search with regex
- Replace across files with `Ctrl+Shift+H`

### Split Editor

`Ctrl+\` to split editor:
- Keep `SignaturePad.pas` on left
- Keep `MainForm.pas` on right
- Edit both simultaneously

### Terminal Shortcuts

- `Ctrl+` ` - Toggle terminal
- `Ctrl+Shift+` ` - New terminal
- Right-click file in Explorer → "Open in Integrated Terminal" - Opens terminal in that folder

### Snippets for Pascal (Optional)

Create custom snippets: `Ctrl+Shift+P` → "Preferences: Configure User Snippets" → "Pascal"

Example snippet for a property:
```json
{
  "Pascal Property": {
    "prefix": "prop",
    "body": [
      "private",
      "  F${1:PropertyName}: ${2:Type};",
      "  procedure Set${1}(AValue: ${2});",
      "public",
      "  property ${1}: ${2} read F${1} write Set${1};"
    ]
  }
}
```

## Troubleshooting

### Issue: Component doesn't appear in Lazarus

**Solution in VS Code terminal:**
```powershell
claude-code "Debug why SignaturePad component isn't appearing in Lazarus IDE. Check package registration and component registration code."
```

### Issue: Flickering during drawing

**Solution:**
```powershell
claude-code "Fix flickering in TSignaturePad by implementing proper double-buffering. Ensure Paint method only copies from buffer bitmap."
```

**Debug in VS Code**: Add `WriteLn()` statements to output debug info to the terminal when running from command line.

### Issue: Lines are jagged

**Solution:**
```powershell
claude-code "Improve line rendering in TSignaturePad by:
1. Using Canvas.Pen.Width properly
2. Implementing anti-aliasing if available
3. Adding pen.EndCap := pecRound for smooth line ends"
```

### Issue: Memory leak detected

**Solution:**
```powershell
claude-code "Review TSignaturePad destructor and ensure all TStroke objects and their point lists are properly freed. Add try-finally blocks where needed."
```

### Issue: Can't find unit in uses clause

**Solution**: 
1. In VS Code, check the unit search path in the .lpi file
2. Use Claude Code:
```powershell
claude-code "Fix unit search path in SignaturePadDemo.lpi to properly reference ../src directory"
```

### VS Code Terminal Issues

**Issue**: Terminal doesn't recognize `lazbuild` command

**Solution**: Add Lazarus to your PATH:
1. Press `Win+X` → "System"
2. "Advanced system settings" → "Environment Variables"
3. Add `C:\lazarus` (or your installation path) to PATH
4. Restart VS Code

## Quick Commands Reference

### Claude Code Commands (in VS Code terminal)

**Start new feature:**
```powershell
claude-code "Add [feature description] to TSignaturePad"
```

**Fix bug:**
```powershell
claude-code "Fix bug: [description of issue]"
```

**Refactor:**
```powershell
claude-code "Refactor [unit/method name] to improve [aspect]"
```

**Test:**
```powershell
claude-code "Create unit tests for [functionality]"
```

**Document:**
```powershell
claude-code "Add XML documentation comments to all public methods in [unit]"
```

### VS Code Keyboard Shortcuts Summary

| Shortcut | Action |
|----------|--------|
| `Ctrl+` ` | Toggle terminal |
| `Ctrl+Shift+` ` | New terminal |
| `Ctrl+Shift+B` | Build (if task configured) |
| `Ctrl+Shift+E` | Explorer |
| `Ctrl+Shift+F` | Search in files |
| `Ctrl+Shift+G` | Source control |
| `Ctrl+Shift+V` | Markdown preview |
| `Ctrl+P` | Quick open file |
| `Ctrl+Shift+O` | Go to symbol |
| `Ctrl+\` | Split editor |
| `F12` | Go to definition |

## Workflow Summary

Your optimal workflow with VS Code:

1. **Code Editing**: VS Code (syntax highlighting, multi-cursor, etc.)
2. **Visual Form Design**: Lazarus IDE
3. **AI Assistance**: Claude Code in VS Code terminal
4. **Building**: VS Code task (`Ctrl+Shift+B`) or terminal
5. **Version Control**: VS Code Git integration (`Ctrl+Shift+G`)
6. **Documentation**: VS Code with Markdown preview

## Next Steps

1. ✅ Complete basic signature capture
2. ✅ Implement save/load functionality
3. ⬜ Add advanced features (undo, pen pressure)
4. ⬜ Create comprehensive documentation
5. ⬜ Publish to GitHub
6. ⬜ Share with Pascal community

## Additional Resources

### VS Code Extensions for Pascal Development

Install these in VS Code (`Ctrl+Shift+X`):
- **OmniPascal** or **Pascal** - Syntax highlighting
- **Error Lens** - Inline errors
- **Better Comments** - Enhanced comments
- **GitLens** - Advanced Git features
- **Code Spell Checker** - Catch typos in comments
- **Todo Tree** - Track TODO comments

### Lazarus Resources
- Tutorial: https://wiki.lazarus.freepascal.org/Lazarus_Tutorial
- Component Development: https://wiki.lazarus.freepascal.org/Creating_a_component
- Forum: https://forum.lazarus.freepascal.org/

### Claude Code Tips
- Be specific in your requests
- Ask for explanations if code is unclear
- Request error handling for production code
- Ask for comments and documentation
- Use in VS Code terminal for seamless workflow

### VS Code + Pascal Resources
- Pascal Language Server: Consider setting up for better IntelliSense
- VS Code can work with Free Pascal debugger (gdb)
- Configure tasks.json for one-click builds

### Community
- Share your component on Lazarus forums
- Consider adding to "awesome-pascal" lists
- Create example applications for different use cases
- Share your VS Code setup/tasks for other Pascal developers

## Success Criteria

Your signature pad is ready when:
- ✅ Smooth drawing with mouse/stylus
- ✅ Clear functionality works
- ✅ Can save as PNG image
- ✅ Can load PNG images
- ✅ No flickering or performance issues
- ✅ Memory is properly managed
- ✅ Can be installed as IDE component
- ✅ Documentation is complete

---

**Happy Coding with VS Code!** 🎉

If you get stuck at any point, remember Claude Code is there to help right in your VS Code terminal. Just describe your issue or what you want to achieve, and it will guide you through the solution.

**Your VS Code Advantage**: With your familiarity with VS Code from your Ignition and .NET development work, you'll find this workflow natural. The integrated terminal keeps everything in one place, and you can leverage all your favorite VS Code features while developing Pascal applications.

For more detailed information, refer to **CLAUDE.md** for architecture details and **API.md** (once generated) for the complete API reference.

**Pro Tip**: Save your VS Code workspace (`File` → `Save Workspace As...`) to preserve all your terminal configurations, tasks, and settings for this project!
