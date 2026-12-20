# NotesManager
This is a small application aiming for taking notes during classes.

The main design goal was to provide a very simple ui with very simple
text editing functionality.

My personal use case was running this app as a full-screen application
on a laptop for a student to take notes during class with guarantee
that the note taking application has no network access for auto correction
or spell checking.

## Features
The currently provided features are (in no particular order):

- Automatic saving of edited files
- Ordering files with automatic file names
- Access protection through PIN (supplied through config file)
- Full backup automatically to attached USB storage
- List of topics (e.g. classes) can be supplied via config file
- Automatic UI translation to Englisch and German (based on desktop language)
- Minimal richtext formatting through simple ui elements
- Saving of richtext and plaintext files next to each other

# Dependencies
In order to use NotesManager, the following requisites are needed:

- Qt (tested with Qt 5.15 and Qt 6.8)
- QUdev library (added as git module)
- fatcow icons (added as git module)
- udiskie-umount for unmounting USB driver after backup
- MRichTextEditor

# Screenshot

![Main window showing an open note](screenshots/notesmanager.png)
