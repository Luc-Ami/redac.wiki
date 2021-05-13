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



**Version 0.2**

![Screenshot Redac v 0.2](https://nsa40.casimages.com/img/2021/05/12/21051208011988514.png)


**version 0.2 headerbar**

![Header Bar](https://nsa40.casimages.com/img/2021/05/12/21051208223872634.png)

(1) window's buttons (in the left side for Ubuntu)

(2) button to switch to **notes editor**

(3) button to switch to **reference/PDF editor**

(4) button to switch to **sketch editor** 

(5) path to current file (only for current **note**)

(6) indicator for note's status : modified or not

(7) main menu **sandwich** button

(8) settings button




**version 0.2 toolbar**


![main toolbar](https://nsa40.casimages.com/img/2021/05/06/2105061027209886.png)



You can recognize, from upper left corner :

(1) buttons : Bold, Italic, Underline

(2) buttons : superscript, subscript, strikethrought

(3) highlight text

(4) set quotation style

(5) buttons : align left, align center, align right, justify

(6) remove all formatings

(7) undo last operation

(8) PDF and Sketch tools : select text (only for PDFs), screenshot, highlight text (only for PDFs), annotation, free drawing tool (only for sketches), choose colour (for highlight in Pdfs, for drawings in sketches)

(9) Audio files tools : playing speed, play/pause, current playing position, total duration, jump backward, jump forward, goto time


> tip : there is various shortcuts ; if you press simultaneously **CTRL**+**F1**, you get a dialog with ALL other shortcuts.


**Version 0.2 statusbar**

![statusbar](https://nsa40.casimages.com/img/2021/05/13/210513033418682974.png)

(1) various informations about current note

(2) type here a word to search inside note (when you are in Note module) or inside a PDF (when your are in Reference module)

(3) search results

(4) buttons to jump to next or previous hit when a word has been found

(5) replace button (unlocked ONLY in note module, you can't replace anything in Reference module)

(6) area to type a word used to replace (unlocked ONLY in note module, you can't replace anything in Reference module)

(7) another information zone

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