# Welcome to the redac wiki!
## Index 
**Basic**
- Presentation : current page
- [Basic operations : Note editor](https://github.com/Luc-Ami/redac/wiki/11-Basic-operations-:-note-editor)
- [Basic operations : PDF reader editor](https://github.com/Luc-Ami/redac/wiki/12-Basic-operations-:-PDF-reader-editor)
- [Basic operations : Sketch editor](https://github.com/Luc-Ami/redac/wiki/13-Basic-operations-:-sketch-editor)
- [Basic operations : Audio player](https://github.com/Luc-Ami/redac/wiki/14-Basic-operations-:-audio-player)

**Advanced**
- [Advanced operations : search & replace](https://github.com/Luc-Ami/redac/wiki/16-Advanced-operations-:-search,-replace)
- [Advanced operations : from PDF to Note by Sketch](https://github.com/Luc-Ami/redac/wiki/17-Advanced-operations-:-from-PDF-to-Note-by-Sketch)
- [Advanced operations : from standard applications to Redac](https://github.com/Luc-Ami/redac/wiki/18-Advanced-operations-:-from-standard-applications-to-Redac)

**Appendix**
- [Main menu and settings](https://github.com/Luc-Ami/redac/wiki/Appendix-1-:-main-menu-and-settings)
- [Files](https://github.com/Luc-Ami/redac/wiki/Appendix-2-:-files)

![Redac Icon](https://nsa40.casimages.com/img/2019/04/21/190421110735999272.png)
Redac is a small project, intended to give Gnu/linux users a swiss-knife tool to 
- take rich text notes
- open and modify PDF files.
- trace quick sketches

and, of course 

- interconnect Notes, PDF and sketches.
- export notes, with all formattings and images, to almost all word processors, by using ms-RTF format.
- play audio files for Social sciences transcriptions.
- export modified PDF.
- auto-save, auto-reload notes.

> Redac is a project intended to students and teachers. Indeed, it's set-up on academic working-flow. Listen the course or a respondent interview, read a PDF reference document along the course, highlight inside it, build rapid sketches for ideas or teacher demos, and so on ... 

# Redac GUI
Redac is a small utility : full Gtk3, but less than 900 Kb on 64 bits system ! I like ElementaryOs and Apple's guidelines. So, there isn't any global menu, don’t search for it ;-)
Redac is a trade-off between complete and useful features, and not so stressing interface, with as less as possible buttons.

**Version 0.1**

![iHM preview](https://nsa40.casimages.com/img/2019/04/21/19042111032873051.png)


**Version 0.2**

![Screenshot Redac v 0.2](https://nsa40.casimages.com/img/2021/05/01/210501113155676751.png)

You can recognize, from upper left corner 
![toolbars](https://nsa40.casimages.com/img/2019/04/21/190421103816252240.png)

- the classic **"sandwich"** button to call the sole menu.
- near the sandwich, a so classic **preferences button** ... to invoke very few preferences ;-)
- and now 3 buttons (_tabs_) to **switch** between Note editor, PDF reader/editor and Sketch editor.
- near preference button, the **complete path** to the current file, and its state (saved or modified)
And now, just bottom, the very classic **toolbar** : move your mouse pointer over buttons to get an help bubble.
Now, the Note editor **main window**, and after it, the **status bar** and **search area**.
> tip : there is various shortcuts ; if you press simultaneously **CTRL**+**F1**, you get a dialog with ALL other shortcuts.

**version 0.2 toolbar**

![main toolbar](https://nsa40.casimages.com/img/2021/05/06/2105061027209886.png)

(1) buttons : Bold, Italic, Underline
(2) buttons : superscript, subscript, strikethrought
(3) highlight text
(4) set quotation style
(5) buttons : align left, align center, align right, justify
(6) remove all formatings
(7) undo last operation
(8) PDF and Sketch tools : select text (only for PDFs), screenshot, highlight text (only for PDFs), annotation, free drawing tool (only for sketches), choose colour (for highlight in Pdfs, for drawings in sketches)
(9) Audio files tools : playing speed, play/pause, current playing position, total duration, jump backward, jump forward, goto time


# Redac workflow

Here is a diagram to explain (and suggest) how you can work with Redac ; the **masterpiece** is the Note editor, but the three other modules can **operate** with it.

![Redac workflow](https://nsa40.casimages.com/img/2019/04/21/190421054041234446.png)

# Redac menus

As already said, I've limited the main menu to very few and usefull operations
- set-up a **new** note
- open a **previous** note
- **merge** with a text file.
- open and save a **PDF** file
- open an **audio** file.
- save a sketch.
- help menu.
> tip : there isn't any 'quit menu' : just click on window's close button or use the shortcut **CTRL**+**Q**. And take it easy : **your work will automatically saved**