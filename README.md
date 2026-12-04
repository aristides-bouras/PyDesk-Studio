# PyDesk Studio

A visual **Python 3** IDE for building **console apps** and **forms apps** (windows with buttons, text boxes, lists and
more, built on tkinter) on Windows and Linux. Design a window by dragging controls onto it, double-click a button to
write what it does, and press <kbd>F5</kbd>: the way Visual Studio works, but for Python.

It is made for learning: for beginners working on their own, for students, and for the teachers who teach them. It is
available in English and Greek (**View → Language**).

### ⬇ Download the latest version

**Windows 10 / 11**
- **[Microsoft Store](https://apps.microsoft.com/detail/9nv4311jjxpb)**: recommended, it installs and updates itself
- [Setup](https://github.com/aristides-bouras/PyDesk-Studio/releases/latest/download/PyDesk-Studio-setup.exe): for all
  the users of the computer
- [Portable](https://github.com/aristides-bouras/PyDesk-Studio/releases/latest/download/PyDesk-Studio-portable.exe): a
  single file, without installation (e.g. from a USB stick)

**Linux 64-bit**
- [Ubuntu, Linux Mint, Debian (.deb)](https://github.com/aristides-bouras/PyDesk-Studio/releases/latest/download/pydesk-studio_amd64.deb)
- [Without installation (.tar.gz)](https://github.com/aristides-bouras/PyDesk-Studio/releases/latest/download/pydesk-studio-linux-x64.tar.gz)

[Installation](#installation) · [License](#license) · [Privacy](PRIVACY.md)

![The forms designer: the Snake game example in Design view, with the Toolbox and the Properties of a button](images/designer.png)

| Debugging step by step | A forms app running |
|---|---|
| ![Debugging bubble sort: the list is drawn as boxes, with an arrow for the index j](images/debugging.png) | ![The Snake game example running](images/game.png) |

| Flowchart of a program | Memory visualizer |
|---|---|
| ![The flowchart of a program with a while loop and if statements, drawn from its code](images/flowchart.png) | ![The Memory visualizer during a recursive binary search: three calls, each with its own low, mid and high on the same list](images/visualizer.png) |

## Forms apps

**New ▾ → Forms app** creates a project: a folder with the startup form and a `main.py` that starts it.

- **Designer.** Each form opens in one tab with two sub-tabs, **Design** and **Code**. Drag controls from the
  **Toolbox** onto the form, then move and resize them with the mouse or the arrow keys. You can align them, make them
  the same size or spread them evenly, and snap them to the grid. <kbd>Ctrl</kbd>+<kbd>Z</kbd> /
  <kbd>Ctrl</kbd>+<kbd>Y</kbd> undo and redo in the designer too.
- **Controls.** All the usual tkinter and ttk controls: Label, Button, Entry, Text, Checkbutton, Radiobutton, Listbox,
  Combobox, Spinbox, Scale, Canvas, Frame, LabelFrame, Notebook, Treeview, Progressbar, Scrollbar, PanedWindow,
  OptionMenu and more. There are also extra ones:
  - PictureBox (images);
  - DateEntry and Calendar;
  - Sheet (a spreadsheet grid);
  - Chart (matplotlib);
  - QRCode;
  - LinkLabel.

  The form can also have a menu bar, timers and dialogs: open/save file, folder, color, input and message box.
- **Properties and Events**, as in Visual Studio. Double-click a control, or an event in the list, and its handler is
  written for you, e.g. `newGameButton_click`, `window_key_down`. The code that builds the form is generated in a
  marked region and kept in sync with the designer, so your own code stays yours.
- **Rename** a control, and its name changes everywhere it is used. This includes its event handlers and the other
  files of the project. The status bar says what changed.
- **Projects.** Add more forms and modules (**Add ▾**). The project's `main.py` opens as **Project properties**, where
  you choose the startup form, the icon, the application's name, version and author, and its look (ttk theme, High
  DPI). <kbd>F5</kbd> runs the project from any of its tabs.
- **Examples** (**File → Examples**, or the welcome page): nine complete games built with forms, with their code:
  - Snake;
  - Brick Breaker;
  - Falling Blocks;
  - Hangman;
  - Tic-tac-toe;
  - Memory;
  - Minesweeper;
  - Hit the Target;
  - Ping-Pong.

  Each one opens as your own copy in `Documents\Python\Examples`, ready to change.

## Tools

- **Package manager** (**Tools → Package manager**): search PyPI, then install, upgrade or remove packages, with
  recommended ones for beginners. If a program stops with `ModuleNotFoundError`, the Shell offers to install the
  missing package. You choose whether a package is installed for all users or only for you.
- **Export executable** (**Tools → Export executable**): turns a program or a whole forms project into a single
  executable file (`.exe` on Windows, built with PyInstaller), with its icon, version and the files it uses. It runs on
  computers without Python.

## Writing and running code

**Writing code.** The editor is Monaco (the editor of VS Code), with IDLE-style colors.
- Automatic indentation after `:`, and ready-made snippets: `for` + <kbd>Tab</kbd> becomes `for variable in range(…):`.
- Suggestions (autocomplete) and explanations for every statement, function and method, with the mouse over it. With
  the mouse over a line: «What does this line do?», e.g. «i takes the values 1, 3, 5 in turn».
- Syntax errors are underlined as you type.
- Tabs for many files. Code pasted from a PDF or Word (curly quotes, dashes) is corrected on paste.
- An automatic backup every 10 seconds: after a power cut the application offers to restore your work.

**Running.** <kbd>F5</kbd>: the program is saved and runs.
- The Shell, at the bottom, shows the output; `input()` is typed right into it. After the program ends, its variables
  are available at the `>>>` prompt, with history on ↑ / ↓.
- **Debugging** (Run → Debug program, or <kbd>F10</kbd>): the program runs step by step, as in Visual Studio:
  **Next line** (Step over, <kbd>F10</kbd>), **Step into** (<kbd>F11</kbd>), **Step out**
  (<kbd>Shift</kbd>+<kbd>F11</kbd>) and **Step back**. The running line is highlighted, and in **Variables** the
  values change in front of you (including the local ones of a function). Lists are drawn as boxes, with their
  positions and arrows for the indexes (`A[i]`).
- **Breakpoints** (click left of the line number, or <kbd>F9</kbd>): the program stops there, both in a normal run and
  in debugging. **Run to cursor**: <kbd>Ctrl</kbd>+<kbd>F10</kbd>.
- **📄 Input data** (Run → Input value generator…, <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd>, or right-click on
  📄 in the toolbar): the input values of a program in a file next to it (`evens.py` → `evens.dat`), one per line; `?`
  on a line means «from the keyboard»; lines with `#` and empty lines do not count. With the **📄** switch on, each
  `input()` takes the next value in turn, shown in the Shell as if typed; when they run out, the next ones are asked
  from the keyboard. The **generator** makes numbers, names, full names, cities, countries, capitals, lakes, rivers,
  mountains, products and more (in order, without repeats, in capitals), and **records** of up to three columns for
  parallel lists (name, city, grade, …).
- **Memory visualizer** (Run → Memory visualizer): while debugging, the variables and every function call (frames),
  with arrows to the lists, dictionaries and other objects they point to. You see when two variables are the same
  list, and every call of a recursive function with its own values.
- **Trace table**, as you would make it in your notebook, with export to Excel and PDF; a **flowchart** of the
  program that changes as you type.

**Errors.** The traceback has links that go to the line, and the line of the error turns red. The **Assistant**
explains what the error means and what to try, with a «wrong / right» example, and recognizes common traps:
text from `input()` used as a number, `A = A.sort()`, a `while` loop that never ends, and many more.

**Help with the material.** **«Remember»** has ready Python 3 examples that go into the editor with one click: basic
algorithms (maximum, searching, bubble sort, frequencies, …), stacks and queues, files, classes, and a list of ready
conditions and formulas. **Theory questions** (True/False and multiple choice) explain every answer, and «▶ Try it»
runs the code of the question. A **tip of the day** appears when the application opens.

**Files.** The **Files** column (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>E</kbd>), like the Explorer of VS Code, starts
from the `Python` folder in your Documents, where programs are saved. It also goes to any other folder or drive (e.g.
USB), with new file or folder, rename (<kbd>F2</kbd>), delete to the Recycle Bin (<kbd>Delete</kbd>) and multiple
selection.

## For teachers: the «Classroom»

On the local network of the computer lab, without internet:
- you see the code of every student live, with their cursor line and syntax errors;
- a student «raises a hand» ✋ (<kbd>F8</kbd>) and you see it at once, with a notification;
- **📺 Presentation**: students see your code and your Shell on their own screens, and their editor and Shell can be
  locked while the presentation lasts («🔒 Everyone here»). You decide whether copying the code is allowed;
- **Teacher exercises**: you write exercises in categories of your classes (Exercises → Manage exercises, or by hand in
  the `Teacher exercises` folder in Documents\Python, one subfolder per class), and they reach the students' Exercises menu by themselves: on every change for those
  connected to the Classroom, and when the student's application opens (if yours is open). Without the teacher, the
  student sees the exercises of the last time;
- **🧩 Code arrangement (Parsons problems)**: in Manage exercises you also write the correct solution; a line ending
  with `# trap` is a wrong extra line («Hard» level; without traps: «Medium»). The student gets the lines shuffled and
  without indentation, and drags them into the program in the right order and indentation. «✔ Check» marks the first
  wrong line with a hint. In the Classroom the student's card shows the progress, e.g. «🧩 ✔ 3» (solved in 3 tries);
- **📤 Exercise**: choose one of your exercises or write a new one on the spot, and «Send to everyone» opens it in a
  new tab for every connected student, with the statement at the top. No timer; the Assistant and «Remember» stay
  available;
- **📝 Test**: an exercise written for the test opens for everyone, with a timer. While it lasts, the Assistant,
  «Remember», the explanations and the tips are hidden, and pasting works only with what the student copied from
  their own code. At the end the work is handed in by itself, together with the statement;
- **🎯 Quiz**: questions from the Theory questions, from the sections you choose, with or without a time limit per
  question. Students join with a nickname and answer from their screens; «Reveal» shows everyone the correct answer
  and the percentages. Only correct answers count, not speed. At the end you get a nickname × question table and the
  questions that need revision, which you can save for Excel; the ranking is shown to students only if you choose so;
- **Hand in exercise** (student, **Classroom → Hand in exercise…**): any program, saved first. With the Classroom
  open it goes at once, with the name the student gave when connecting; without it, a window asks for name, teacher
  computer and code. Hand-ins are saved in the `Python` folder of your Documents, under the hand-ins folder: each of
  your exercises in its own folder, any other program in the day's submissions. A new hand-in replaces the previous
  one. In the Classroom window, **📥 Hand-ins: N** counts those that arrived and opens their folder.

**Role.** On first start the application asks who uses it (it changes with a click on the role badge, in the middle of
the toolbar):
- **Student**: the teacher's exercises, the Classroom and the theory questions. In **Exercises → My class** the
  student chooses their class among the teacher's classes; until then they see all of them.
- **Teacher**: everything, with Manage exercises, **Exercises → Classes…** (a separate form where the teacher adds,
  renames and deletes their own classes, e.g. «Year 10») and Teacher mode.
- **Individual**: for learning on your own, without a class or a teacher: no Classroom and no Exercises menu.

Getting started:
1. On your computer: **Classroom → Teacher mode… → Start class**. The screen shows the **computer name** and the
   **class code** (12 digits).
2. Once on each student computer: **Classroom → Teacher details…** (or Hand in exercise), with these two. From then on
   **the connection is automatic**: the student's application looks for your computer in the background and connects
   whenever you open the class; when you close it, it waits for the next time. Students have no «Connect» or
   «Disconnect».
3. Once connected, the student sees that **you can see the code they write in the application** (not their screen)
   and types their name. The cards show **«PC07 · Name»**: the computer is the seat in the lab, and the name is kept
   only for that session.

Student computers need no settings and no administrator rights, and your IP address may change (DHCP): your computer
is found by its name and by broadcast. The class code comes from a key created the first time and kept in your
profile, so it does not change from day to day; it can even be written on the wall.

Security: the connection is encrypted (TLS), and a student sends code only to a computer that proves it has the key
of the class code. Another computer in «Teacher mode» (e.g. a student with the portable version) sees nothing, even if
it knows the code. The student always sees, at the bottom right, when you are watching.

On Windows, the first time you open a class the application offers to add a Windows Firewall rule for the Classroom
ports (TCP 41870, UDP 41871, private and domain networks only), which needs administrator rights at that moment.
Student computers need no rule. Details (use in class, security, troubleshooting, protocol):
[docs/classroom.md](docs/classroom.md).

## Installation

It needs **Python 3.8 or newer** (with Tkinter, for programs with windows). The application looks for it in the usual
places: on Windows the installer of python.org (`%LOCALAPPDATA%\Programs\Python\Python3x`, `C:\Program Files\Python3x`,
`C:\Python3x`) and the PATH; on Linux `/usr/bin/python3`, `/usr/local/bin/python3`, the PATH and pyenv. Otherwise, choose
it by clicking the Python indicator at the bottom right; the same click changes the Python in use.

**Windows 10 / 11**:
- [Microsoft Store](https://apps.microsoft.com/detail/9nv4311jjxpb): installed and updated by the Store;
- `PyDesk-Studio-setup.exe`: for all users, with a shortcut and opening of `.py` files;
- `PyDesk-Studio-portable.exe`: a single file, without installation (e.g. from a USB stick).

**Linux 64-bit** (Ubuntu, Linux Mint, Debian and related):
- `pydesk-studio_amd64.deb`: for all users, in the **Programming** menu, with opening of `.py` files:
  ```
  sudo apt install ./pydesk-studio_amd64.deb
  ```
- `pydesk-studio-linux-x64.tar.gz`: without installation; extract and run `./pydesk-studio.sh`.

On Linux:
- The `.deb` package also installs Tkinter and pip (for the Package manager). With the `.tar.gz`, install them
  yourself: `sudo apt install python3-tk python3-pip`.
- **Export executable** needs the `binutils` package: `sudo apt install binutils`. It makes a Linux executable (with
  no extension), which runs only on Linux. It has no icon and no version details, since Linux executables do not
  carry them. To make a Windows `.exe`, export on Windows.
- On recent distributions (Ubuntu 23.04+, Debian 12+, Linux Mint 22+), the system's Python is protected and `pip`
  refuses to install into it. The Package manager and Export executable then install packages (and PyInstaller) for
  your user only, in `~/.local`. The system's packages are left untouched.

The file names have no version number, so the download links always give the latest one, e.g.
`https://github.com/aristides-bouras/PyDesk-Studio/releases/latest/download/PyDesk-Studio-setup.exe`.

## Updates

A few seconds after it opens (and from **Help → Check for updates…**) the application checks whether there is a new
version in the **GitHub Releases** of
[aristides-bouras/PyDesk-Studio](https://github.com/aristides-bouras/PyDesk-Studio/releases). An installation made
with the setup updates itself (with administrator permission); the portable and Linux versions open the page of the
new version. Without internet nothing is shown.

## Feedback

Found a bug or have an idea? Open an [issue](https://github.com/aristides-bouras/PyDesk-Studio/issues).

## License

PyDesk Studio is used under the terms of its license: [LICENSE](LICENSE). This repository
contains the downloads (in [Releases](https://github.com/aristides-bouras/PyDesk-Studio/releases)) and the
documentation, not the source code.

It uses the open-source projects [Monaco Editor](https://github.com/microsoft/monaco-editor),
[Electron](https://www.electronjs.org/) and, for the icons of the Files column, a selection from
[Material Icon Theme](https://github.com/material-extensions/vscode-material-icon-theme), all under the MIT license,
which keep their own licences.

## Privacy

PyDesk Studio collects no personal information: no analytics, no tracking, no advertising. Your programs and files
stay on your computer. Details, including what the Classroom shares on the local network: [PRIVACY.md](PRIVACY.md).
