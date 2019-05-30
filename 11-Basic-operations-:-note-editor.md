# Basic operations : editor

The Note editor is a kind of simplified **word processor**. You get basic formating : bold, italic, underline, superscript, subscript, highlight. And, for paragraphs : align left, align center, align right, and justify (fill).
Since Redac is intended for academic purposes, there is a _special_ paragraph formating as "quotation".
Thanks to GtkSpelling, you have **_auto-correction_** during typing. You can paste images inside text, paste texts from PDF.
> tip : it's usefull to keep in mind all shortcuts, because they are almost the same as other word processors : **CTRL+I** for italic, **CTRL+B** for bold, **CTRL+U** for underline, and so on. Please, use the **help** dialog, called by the shortcut **CTRL+F1**.

You can select text either by mouse click and drag, or with keyboard (press [shift] key and move insertion point).
You can copy to clipboard, cut to clipboard, paste from clipboard.

> tip : the shortcuts are different if clipboard contains text or if clipboard contains image. The clipboard is the **system clipboard**. Thus you can interact with others programs. For example, you can _copy_ an image from The Gimp, and _paste_ it inside Redac.

You can cancel last operation (you can cancel up to 32 last operations).

Here is an example of formated text with image 
![editor-basic](https://nsa40.casimages.com/img/2019/04/21/190421110210712832.png)

Redac  as two interesting features 
- auto saving : it's obvious. You can forgive to set a name for your note ;-) Redac do the job for you. And, **when you restart Redac, the last note is automatically reloaded.**
- auto-exporting : there isn't any "export menu", because, when you save your note, or when you quit Redac, the current note is saved, and **a brother file, in ms-RTF format, is written along the native Redac's note**. 
>tip : native Redac files have **.kw** as extension, and exported files have **.kw.rtf** as extension. For example, if your note's name is **test**, you get TWO files : **test.kw** and **test.kw.rtf**.

Here is the previous file, exported as ms-RTF, and loaded with LibreOffice 
![rtf-imported](https://nsa40.casimages.com/img/2019/04/21/19042111143117090.png)

> disclaimer : due to my coding skills, some formating (like highlighting) seems better imported by Abiword, and LibreOffice than OnlyOffice. I work on this issue, be patient ... but I focus on LibreOffice.

[Home](https://github.com/Luc-Ami/redac/wiki/1-Home)