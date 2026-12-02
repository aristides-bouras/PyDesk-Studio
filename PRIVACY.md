# PyDesk Studio: Privacy Policy

*Last updated: December 2, 2026*

PyDesk Studio is a desktop application for writing and running Python programs. This policy explains what happens
with your information when you use it.

## In short

- PyDesk Studio **does not collect, store or send any personal information to the developer** or to any other
  company.
- It contains **no analytics, no tracking and no advertising**. It does not create user accounts.
- Your programs, files and settings stay **on your own computer**.

## Information that stays on your computer

- **Your programs and files** are saved where you choose, by default in the `Python` folder of your Documents.
- **Settings** (for example language, theme, recent files) and **automatic backups** of unsaved work are kept in the
  application's own folder on your computer, so that your work can be restored after a power cut.

None of this is sent anywhere.

## When PyDesk Studio uses the internet

The application connects to the internet only for the following, and only when needed:

- **Package manager** (Tools → Package manager) and the libraries of the forms designer: when you search for or
  install a Python package, the application contacts the Python Package Index ([pypi.org](https://pypi.org)), and
  Python's own installer (`pip`) downloads the package from there. The request includes the name of the package and
  the technical details that `pip` always sends (such as the versions of Python and of the operating system); as with
  any internet connection, PyPI also sees your IP address. PyPI's own
  [privacy notice](https://policies.python.org/pypi.org/Privacy-Notice/) applies to these requests.
- **Export executable**: if PyInstaller is not installed, it is downloaded from PyPI in the same way.
- **Update check** (versions downloaded from GitHub only; *not* the Microsoft Store version, which is updated by the
  Store): the application reads a small file with the number of the latest version from
  [GitHub](https://github.com/aristides-bouras/PyDesk-Studio/releases). No information about you or your computer is
  included. GitHub's own [privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement)
  applies.
- **Links** that you click (for example to python.org or to a book) open in your web browser.

## The Classroom (local network only)

The Classroom lets a teacher and students in the same computer lab work together. It works **only on the local
network** of the lab, without the internet, and only when the teacher starts a class and the students connect to it:

- A connected student's application sends to the **teacher's computer**: the name the student types when connecting,
  the computer name, the code being written (with the cursor line and syntax errors), a «raised hand», quiz answers
  (with a nickname) and the exercises the student hands in.
- The teacher's computer sends to the students: exercises, tests, quiz questions and, during a presentation, the
  teacher's code.
- The connection is **encrypted** (TLS), and a student's application sends code only to a computer that proves it
  has the key of the class code. The student can always see, on screen, when the teacher is watching.
- Hand-ins are saved on the teacher's computer. Nothing is sent to the developer or to any server on the internet.

## Children

PyDesk Studio is designed for learning and may be used by students under 18. Because it does not collect any
personal information, no personal information of children is collected by the developer. Within the Classroom, the
information described above is shared only between the students' and the teacher's computers in the same lab.

## Your Python programs

Programs that you write and run with PyDesk Studio run with the Python installed on your computer. What they do
(for example, whether they connect to the internet) depends on the program itself, not on PyDesk Studio.

## Changes to this policy

If this policy changes, the new version will be published at this address, with a new date at the top.

## Contact

For questions about this policy, open an issue at
[github.com/aristides-bouras/PyDesk-Studio](https://github.com/aristides-bouras/PyDesk-Studio/issues).
