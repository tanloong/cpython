.. _tut-appendix:

********
Appendix
********


.. _tut-interac:

Interactive Mode
================

There are two variants of the interactive :term:`REPL`.  The classic
basic interpreter is supported on all platforms with minimal line
control capabilities.

Since Python 3.13, a new interactive shell is used by default.
This one supports color, multiline editing, history browsing, and
paste mode.  To disable color, see :ref:`using-on-controlling-color` for
details.  The following shortcuts are available in the new interactive shell:

.. list-table::
   :header-rows: 1

   * - Shortcut
     - Action
   * - :kbd:`Left` / :kbd:`Ctrl+B`
     - Go left one character
   * - :kbd:`Right` / :kbd:`Ctrl+F`
     - Go right one character
   * - :kbd:`Up`
     - Go up one line, or recall previous block at the first line
   * - :kbd:`Down`
     - Go down one line, or recall next block at the last line
   * - :kbd:`Ctrl+P`
     - Previous block
   * - :kbd:`Ctrl+N`
     - Next block
   * - :kbd:`Ctrl+L`
     - Clear screen
   * - :kbd:`Ctrl+C`
     - Cancel / interrupt
   * - :kbd:`Ctrl+D`
     - Exit REPL on an empty line (sends EOF; works on Linux/Mac); otherwise delete the character to the right
   * - :kbd:`Ctrl+Z` + :kbd:`Enter`
     - Exit REPL (sends EOF; works on Windows)
   * - :kbd:`Tab`
     - Autocompletion
   * - :kbd:`Alt+Enter`
     - Run current code block
   * - :kbd:`Ctrl+R`
     - Search backward in history
   * - :kbd:`Ctrl+S`
     - Search forward in history
   * - :kbd:`PageUp`
     - Search backward in history for a block with any line starting with the current line up to the cursor
   * - :kbd:`PageDown`
     - Search forward in history for a block with any line starting with the current line up to the cursor
   * - :kbd:`Alt+R`
     - Restore the current history block to its original text, discarding any edits
   * - :kbd:`Ctrl+O`
     - Run the current block and recall the next history block; only recalls a next block when the current block was recalled from history, otherwise it just runs the current block
   * - :kbd:`Ctrl+A` / :kbd:`Home`
     - Go to beginning of line
   * - :kbd:`Ctrl+E` / :kbd:`End`
     - Go to end of line
   * - :kbd:`Ctrl+Left` / :kbd:`Alt+B`
     - Go back one word
   * - :kbd:`Ctrl+Right` / :kbd:`Alt+F`
     - Go forward one word
   * - :kbd:`Backspace`
     - Delete the character to the left; at the start of an indented line, remove one indentation level
   * - :kbd:`Ctrl+H`
     - Delete the character to the left
   * - :kbd:`F1`
     - Enter the interactive help browser :mod:`pydoc`
   * - :kbd:`F2`
     - Enter history mode for browsing command-line history with neither output nor the :term:`>>>` and :term:`...` prompts
   * - :kbd:`F3`
     - Enter paste mode, which makes pasting larger blocks of code easier; press :kbd:`F3` again to return to the regular prompt
   * - :kbd:`Ctrl+K`
     - Kill to end of line
   * - :kbd:`Ctrl+U`
     - Kill to start of line
   * - :kbd:`Alt+Backspace`
     - Kill to start of word
   * - :kbd:`Alt+D`
     - Kill to end of word
   * - :kbd:`Ctrl+W`
     - Kill the word to the left
   * - :kbd:`Ctrl+Y`
     - Paste (yank) previously "killed" text; use after a *kill* command
   * - :kbd:`Alt+Y`
     - Cycle through "kill ring"; press repeatedly after :kbd:`Ctrl+Y`
   * - :kbd:`Alt+.` / :kbd:`Alt+_`
     - Insert the last whitespace-separated word from the previous history block; press again for earlier blocks
   * - :kbd:`Ctrl+T`
     - Transpose the characters before and after the cursor (for example, with the cursor between ``r`` and ``o`` in ``improt``, swap them to make ``import``)
   * - :kbd:`Alt+<digit>`
     - Repeat the next command N times (for example, press :kbd:`Alt+3` then :kbd:`Left` to move left three characters)

When using the new interactive shell, exit the shell by typing :kbd:`exit`
or :kbd:`quit`. Adding call parentheses after those commands is not
required.

If the new interactive shell is not desired, it can be disabled via
the :envvar:`PYTHON_BASIC_REPL` environment variable.

.. _tut-error:

Error Handling
--------------

When an error occurs, the interpreter prints an error message and a stack trace.
In interactive mode, it then returns to the primary prompt; when input came from
a file, it exits with a nonzero exit status after printing the stack trace.
(Exceptions handled by an :keyword:`except` clause in a :keyword:`try` statement
are not errors in this context.)  Some errors are unconditionally fatal and
cause an exit with a nonzero exit status; this applies to internal inconsistencies and
some cases of running out of memory.  All error messages are written to the
standard error stream; normal output from executed commands is written to
standard output.

Typing the interrupt character (usually :kbd:`Control-C` or :kbd:`Delete`) to the primary or
secondary prompt cancels the input and returns to the primary prompt. [#]_
Typing an interrupt while a command is executing raises the
:exc:`KeyboardInterrupt` exception, which may be handled by a :keyword:`try`
statement.


.. _tut-scripts:

Executable Python Scripts
-------------------------

On BSD'ish Unix systems, Python scripts can be made directly executable, like
shell scripts, by putting the line ::

   #!/usr/bin/env python3

(assuming that the interpreter is on the user's :envvar:`PATH`) at the beginning
of the script and giving the file an executable mode.  The ``#!`` must be the
first two characters of the file.  On some platforms, this first line must end
with a Unix-style line ending (``'\n'``), not a Windows (``'\r\n'``) line
ending.  Note that the hash, or pound, character, ``'#'``, is used to start a
comment in Python.

The script can be given an executable mode, or permission, using the
:program:`chmod` command.

.. code-block:: shell-session

   $ chmod +x myscript.py

On Windows systems, there is no notion of an "executable mode".  The Python
installer automatically associates ``.py`` files with ``python.exe`` so that
a double-click on a Python file will run it as a script.  The extension can
also be ``.pyw``, in that case, the console window that normally appears is
suppressed.


.. _tut-startup:

The Interactive Startup File
----------------------------

When you use Python interactively, it is frequently handy to have some standard
commands executed every time the interpreter is started.  You can do this by
setting an environment variable named :envvar:`PYTHONSTARTUP` to the name of a
file containing your start-up commands.  This is similar to the :file:`.profile`
feature of the Unix shells.

This file is only read in interactive sessions, not when Python reads commands
from a script, and not when :file:`/dev/tty` is given as the explicit source of
commands (which otherwise behaves like an interactive session).  It is executed
in the same namespace where interactive commands are executed, so that objects
that it defines or imports can be used without qualification in the interactive
session. You can also change the prompts ``sys.ps1`` and ``sys.ps2`` in this
file.

If you want to read an additional start-up file from the current directory, you
can program this in the global start-up file using code like ``if
os.path.isfile('.pythonrc.py'): exec(open('.pythonrc.py').read())``.
If you want to use the startup file in a script, you must do this explicitly
in the script::

   import os
   filename = os.environ.get('PYTHONSTARTUP')
   if filename and os.path.isfile(filename):
       with open(filename) as fobj:
           startup_file = fobj.read()
       exec(startup_file)


.. _tut-customize:

The Customization Modules
-------------------------

Python provides two hooks to let you customize it: :index:`sitecustomize` and
:index:`usercustomize`.  To see how it works, you need first to find the location
of your user site-packages directory.  Start Python and run this code::

   >>> import site
   >>> site.getusersitepackages()
   '/home/user/.local/lib/python3.x/site-packages'

Now you can create a file named :file:`usercustomize.py` in that directory and
put anything you want in it.  It will affect every invocation of Python, unless
it is started with the :option:`-s` option to disable the automatic import.

:index:`sitecustomize` works in the same way, but is typically created by an
administrator of the computer in the global site-packages directory, and is
imported before :index:`usercustomize`.  See the documentation of the :mod:`site`
module for more details.


.. rubric:: Footnotes

.. [#] A problem with the GNU Readline package may prevent this.
