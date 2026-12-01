# The «Classroom»

From their own computer, the teacher sees **the code of every student, as it is being written**, and who **raises a
hand** ✋ for help. With **📺 Presentation** it also works the other way round: the students see on their own screens
the teacher's code and whatever it prints when it runs. Everything stays inside the school's local network, without
internet, accounts or a server.

1. [In short](#in-short)
2. [The first time](#the-first-time)
3. [In class](#in-class)
4. [Presentation](#presentation)
5. [The class code and the teacher's key](#the-class-code-and-the-teachers-key)
6. [Security and privacy](#security-and-privacy)
7. [When something does not work](#when-something-does-not-work)
8. [Technical details](#technical-details)

## In short

- Teacher: **Classroom → Teacher mode… → Start class**. The screen shows the **computer name** (e.g. `LAB1-PC00`) and
  the **class code** (12 digits, e.g. `4821 0937 5512`).
- Student, once on each computer: **Classroom → Teacher details…**, with these two. From then on the student's
  application finds the teacher on the network and connects by itself whenever the class is open.

The class code **stays the same**: it comes from a key that is created by itself the first time and stays in the
teacher's profile. It is not secret; it can be written on a piece of paper on the wall. A student connects **only** to
a computer that proves it has this key ([Security](#security-and-privacy)).

Student computers need nothing except the application: no settings and no administrator rights. The teacher's IP
address may change every day (DHCP).

## The first time

All the computers on the **same local network**, with the **same version** of the application ([Versions](#versions)).

**Teacher computer, Windows.** The installer does not touch the Firewall (antivirus programs used to hold back
installers that changed rules). The first time the teacher opens a class, the application offers the rule (TCP 41870,
UDP 41871, private and domain networks only), and with «Add» Windows asks for administrator rights
(`src/main/firewall.js`). Otherwise, or with the portable version, Windows asks by itself: allow private and domain
networks. With another firewall (e.g. Norton 360), allow the application in its settings.

**Teacher computer, Linux.** Only if the firewall is active (`sudo ufw status`; on Ubuntu it is not by default):
```
sudo ufw allow 41870/tcp
sudo ufw allow 41871/udp
```

**Student computers.** The application and Python 3; no firewall rule.

**Test.** Start class on the teacher's computer, and enter the teacher details on one student's computer: within a few
seconds the student appears as a card on the teacher's screen. Otherwise: [When something does not
work](#when-something-does-not-work).

## In class

### The teacher

- After **Start class**, the **computer** and the **code** are shown at the top left (students need them only the
  first time).
- **One card per student**: name, computer, file, the lines around their cursor (in color) and the first syntax
  error, if any. Green dot: connected; gray card: disconnected.
- **Click on a card**: the whole code on the right, read-only, live, following the line where the student writes.
  `Esc` closes it.
- **✋ Hand**: those asking for help go to the top, in the order they raised their hand, with a sound. If the window is
  not in front, it flashes and a Windows notification appears. Click on ✋ («Lower the hand»): the hand goes down and the
  student sees that the teacher has noticed.
- **×** on a card: the student is removed and disconnected (they can connect again).
- **Search student**: keeps the cards whose name or computer matches what you type.
- When the class window (or the whole application) closes, the students are disconnected and learn that the class has
  closed; they connect again by themselves the next time the class opens.

### The student

- Once connected, the student types their name; it is kept only while the application is open, and it is also written
  into the empty name line (`# Ονοματεπώνυμο:`) of the comment form of programs.
- While connected, the bottom right shows that the teacher sees their code. While the teacher is not found, it shows
  that the class is being looked for, or what is wrong (wrong code, computer not found), with a click to correct the
  details.
- **✋ Raise hand** (button at the top right, or `F8`); the same button lowers it. Both exist only while the student is
  connected.
- The teacher sees the **tab that is open** at that moment, even if it has not been saved.
- If the connection is lost without the class closing (e.g. a network problem), it reconnects by itself.

## Presentation

Instead of a projector: students see on their screens the teacher's code and Shell, as the teacher writes and runs.

### The teacher

- With the class open: **📺 Presentation** in the class window, or **Classroom → Present to the class** in the main
  window. The bottom right shows that you are presenting; click there (or the button again) to stop.
- Students see the **active tab of the main window** (switch tab, and the presentation switches too), with the
  cursor, the selection (to «point» at lines) and the scrolling.
- The **Shell** arrives too: the output, the values given to `input()`, the errors with the Assistant, the commands at
  `>>>`. In step-by-step debugging (`F10`) students also see the line being run (➜).
- **🔒 Everyone here**: the presentation cannot be hidden and the students' editor is locked; they cannot write or run
  their own code until you turn it off or the presentation ends. (An Alt+Tab to another program cannot be prevented.)
- **📋 Copy**: by default students can copy the code; without it (e.g. in an exercise they must write themselves)
  neither Ctrl+C nor the copy button works.
- The same options are in the **Classroom** menu of the main window. When the class window closes, the presentation
  ends.

### The student

- When it starts, a panel opens above the editor: the teacher's code and, below it, the **teacher's Shell**.
- **A− / A+** (or Ctrl + mouse wheel): text size.
- **Copy to a new tab**: the teacher's code in a new tab of their own, to run or change it (unsaved, so the
  application asks before closing).
- **Hide**: back to their own code; the bottom right keeps a «click to view» indicator.
- With **🔒 Everyone here** it cannot be hidden and their editor is locked. It unlocks when the teacher turns it off,
  when the presentation ends or when the connection is lost: a student is never left locked.
- Whoever connects in the middle of the presentation sees the code and the recent output at once.

## The class code and the teacher's key

The teacher's key, from which the code comes, is the file `classroom-teacher.json` in the settings folder:

| System | Location |
|---|---|
| Windows | `%APPDATA%\PyDesk-Studio\classroom-teacher.json` |
| Linux | `~/.config/PyDesk-Studio/classroom-teacher.json` |

- **An upgrade of the application does not change the code**: the key belongs to the profile, not to the program.
- **The code changes** only if the key is lost: a new account or profile, a new computer, a new installation of the
  operating system, deleting the settings folder. Then students enter the new one once.
- **Two labs**, without a profile that follows the teacher: each teacher computer has its own code. For the same code
  everywhere, copy the key ([below](#copy-of-the-key)).
- **Several teachers** in the same lab: each with their own code; students connect to whichever they enter.

### Copy of the key

Keep a copy of `classroom-teacher.json` (e.g. on a USB stick). For the same code on another computer:
1. install the application and open it once, so the settings folder is created;
2. close the application;
3. copy `classroom-teacher.json` into the settings folder (replacing any that is there);
4. open it and Start class: the code is the same.

> `classroom-teacher.json` is the teacher's **private key**: whoever has it opens a class with your code and sees the
> code of the students who connect there. Never on a student computer or in a shared folder.

### Versions

Teacher and students must speak the same version of the protocol. If a new version of the application changes the
protocol, a student with an older installation is rejected until they upgrade. The simplest way: the whole lab
upgrades together.

## Security and privacy

**Who sees the students' code.** Only the computer that has the key of the code the student entered.
- The connection uses **TLS**: the code travels encrypted.
- Before sending anything, the student's computer checks that the server **proves** it has the private key from which
  the code comes. The computer name is used only to find the teacher on the network; it is not enough for the student
  to trust it.
- Another computer in «Teacher mode» (e.g. a student with the portable version) gets nothing, even if it knows the
  code and pretends to be the teacher: it would need the private key.
- **The code cannot be forged.** Someone would have to find **another** key with the same 12 digits: on average
  ~10<sup>12</sup> attempts, each one through the scrypt algorithm (~0.1 seconds and 32 MB of memory), designed to be
  slow on graphics cards too. In practice, hundreds of years on a modern computer.
- The private key never leaves the teacher's computer.

**Who joins the class.** Whoever knows the code and is on the network. The teacher sees the computer of every student
and removes with × anyone who does not belong to the class. The teacher's code in a presentation is not considered
secret.

**What the student knows.**
- While connected, this is always shown in the status bar.
- Nothing is stored on the teacher's computer: the code exists only in memory, while the class window is open (except
  for exercises and tests that are handed in).
- Only the open tab is sent: no other files, not the screen, not the output of the program.

**Presentation.** A student accepts a presentation only from the connection with the teacher described above. The
presentation shows only the active tab and the Shell of the teacher's main window, never their screen. The code is
shown read-only and never runs by itself on the student's computer: only if the student copies it into a tab of their
own and presses F5.

## When something does not work

| What you see | What to check |
|---|---|
| Wrong class code | The teacher's computer was found, but the code does not match: check the 12 digits on their screen again. If the teacher changed computer or profile, their code is new. |
| The teacher was not found | Has the teacher pressed «Start class»? Is the computer name right? Is everyone on the same network? Does the teacher's firewall allow TCP 41870 and UDP 41871? Does everyone have the same version? |
| The computer name is not found | Without proper DNS, the student enters the teacher's IP address instead of the name (ⓘ on the teacher's screen). On the same local network the teacher is also found by broadcast, even if the name is not. |
| «Port 41870 is already in use» (teacher) | The class is already open in another window or in another account of the same computer. |
| No Windows notification for ✋ | The notification and «Focus» settings of Windows. The sound and the card at the top always work. |
| The same student in two cards | Cards are told apart by computer and user account; from another computer, the same student is a new card. The old one goes away with ×. |

## Technical details

| File | What it does |
|---|---|
| `src/main/classNetwork.js` | `ClassroomHost` (teacher), `ClassroomMember` (student) and the protocol |
| `src/main/lan.js` | Common network code: JSON per line, addresses, broadcast (also for exercise sync) |
| `src/main/teacherKey.js` | Teacher key (ECDSA P-256), TLS certificate, fingerprint, class code |
| `src/main/classroomBridge.js` | IPC: `classroom:*` (student), `teacher:*` (class window), `present:*` (presentation) |
| `src/renderer/classroomClient.js` | Main window: connection, sending code, hand, indicators (student); sending the presentation (teacher) |
| `src/renderer/presentation.js` | The presentation panel on the student's side (`PresentationPanel`) |
| `src/renderer/classboard.html`, `.js`, `.css` | The teacher's class board |
| `src/main/firewall.js` | The firewall rule (offered by the application to the teacher; the installer only removes it on uninstall) |
| `tests/classNetwork.test.js` | Tests with a real TLS server on 127.0.0.1 |
| `scripts/virtual-students.js` | Virtual students for testing: `node scripts/virtual-students.js [count]` |

**Class code.** `scrypt(password = SHA-256 of the SubjectPublicKeyInfo (32 bytes), salt = "PyDesk-Studio classroom code
v1", N = 2^15, r = 8, p = 1, 8 bytes)`, as a big-endian integer, `mod 10^12`, with leading zeros. The student remembers
the code of each fingerprint, so scrypt runs once per key.

**Discovery.**
- Every 3 seconds the student sends UDP `{"app":"PyDesk-Studio","type":"discover","v":1}` to port 41871: to
  `255.255.255.255`, to the broadcast address of each of its networks and to the IPv4 addresses of the teacher's name
  (`dns.lookup`, i.e. DNS, LLMNR or NetBIOS on Windows).
- The teacher answers unicast `{"type":"teacher","v":1,"port":…,"fp":…,"code":…,"host":…}`. Windows accepts a unicast
  reply to a message the computer itself sent, which is why **students need no firewall rule**.
- The reply is not trusted on its own: with another `code` it is ignored (and, if it came from the address or name the
  student entered, it shows «wrong class code»); otherwise the student checks that the code of `fp` really is this one,
  and only then connects.

**Connection.** TLS 1.2 or newer. The certificate is self-signed, so its chain is not checked; what is checked,
**before** anything is sent, is that the class code of the server's public key is the one the student entered. If it
is not, the connection closes and the address is ignored for 30 seconds.

**Messages** (JSON, one per line, up to 512 KB; code up to 200 KB):

```
student → teacher   hello {v, name, user, host}   (first message, within 10 seconds)
                    code  {file, text, cursor:{line,column}, errors:[{line,message}]}
                    hand  {up}
teacher → student   welcome {id, teacher:{name, room}} | reject {reason: version} | hand {up:false} | kick | end
                    present {on, file?, text?, view?:{cursor, sel:[[sl,sc,el,ec]], top, exec}, locked?, copy?}
                    present-out {chunks:[[class, text]]} | present-out {clear:true}
```

- `end` is sent when the teacher closes the class. In closing the application, the teacher waits up to 1.5 seconds
  for the connections to close, so that `end` arrives.
- `present` is a partial update: whatever is missing has not changed, and `text` comes only when the code changes.
  `present {on:false}` ends the presentation. The teacher keeps the state and the last 30 KB of output for whoever
  connects later. A student who cannot keep up (more than 1 MB waiting) loses the updates and then gets the whole state
  from the start. The teacher's main window sends at most one code update per 120 ms and up to 8 KB of output per
  100 ms.

**Tests:** `npm test`, or only the Classroom with `node --test tests/classNetwork.test.js`.

**Many instances on the same computer:** each needs its own `EPAL_USERDATA`, because the single-instance lock concerns
the userData folder. The teacher tells students apart by computer and user account, so from the same computer they
appear as one card.
