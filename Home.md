# Welcome to the ERH wiki!
Extended Running Headers (ERH) is a **startup** script for Adobe InDesign CC (2020).

Text variables used within Running Headers have the unpleasant feature to block text in one unbreakable line. The blocked text also cannot be properly styled.

![Long text in Running Headers](https://i.ibb.co/HtwwKDF/Z1.png)

If the original heading paragraph is numbered, the numbering part in the text in corresponding replacement text of text variable will be lost.

The script changes the standard display of text variables for running headers. Now the text of a long running header can occupy the required number of lines and retains its numbering.

![After script work](https://i.ibb.co/Zh1tVQT/Z2.png)

Using this script reduces the number of main spreads that are commonly used to show or hide certain details of the page design.

For example, the start and end pages of each section differ from regular pages in that they do not have running headings on the first pages, and page numbers are not placed on the last pages if they are placed at the bottom.

The script controls the visibility of text frames containing markers for text variables of such headers and page number markers.

As already noted, the standard methods for displaying running headings do not display the numbering part of a numbered paragraph and, in addition, if a very long paragraph should fall into the heading and it does not fit in the space allotted for the running heading, then very long text is crumpled in only one line.

There is no acceptable way to shorten the text for a running title in the example above.

The proposed script solves the problems listed above.

# Installation
To install the script you need just to unpack the file 'erh2021_3.jsx' into InDesign's **Scripts/Startup Scripts** folder. 

After script installation you should restart the InDesign.

The script starts working immediately after the start of InDesign, do not try to run it like a regular script through the script panel.

To Apple MAC users: The script was tested only on the MS Windows platform. Since there is no dependence on system resources, you can test the script on MacOs.

# How to Start

The script runs automatically in each new session ID. This is due to the continuous monitoring of text updates (insertion and deletion, editing) and the corresponding correction of running headers. 

You do not have to change the usual working style with headlines. Everything that you did before - creating text variables and placing them in text frames on the master spreads, remains as before. The difference is in how running headers will appear on pages.

![Menu Type (InDesign CC 2020)](https://i.ibb.co/Hq0L87L/Z3.png)

In the "**Type**" menu, select "**Extended Running Headers & Page Numbering**" and then select "**Start ERH with active document.**" Below in the menu there are three points of rules that can be used. If a rule is activated, it will become checked. 

# How to Cancel
To cancel the Script, use the menu again. After that, the usual software functionality will return.

# What Should Be Foreseen 
It may be necessary to increase the height in text frames for running headers since now the text is not blocked by a text variable and is placed freely.

# How to Make Line Breaks
We had to go to the trick and use the **Non-joiner** marker not by its primary purpose.

In the header, which is transferred to the Running Header, before the word you want to start a new line, just insert a _Non-joiner_.
This sign does not have a width at all, so its insertion will not affect the overall appearance.

# How It Works
The main interest in this script will arise among those who produce books. It is also possible that it will be producers of text-oriented magazines.
The rules for arranging running headers and page numbers are as follows:
- headings are not placed on empty pages or on such pages where the entire area is occupied by an illustration;
- headings are not put on the first pages of sections;
- page numbers are not placed on empty pages or pages, the entire area of ​​which is occupied by an illustration;
- page numbers are not put on the last pages of sections.
These rules can be configured through the menu.

Each open document has its own set of rules, so you can keep several documents open at once.

The script runs continuously, tracking the actions of the user. Documents for which the script has not been activated, are not subjected to any processing at all, so you will not need to uninstall the script.

The script will automatically rebuild all the running headers as soon as the user saves the document. The document will be saved after the script runs.

The work produced by this script will remain even if the document is opened on another computer without a script installed.

The document can be edited with any level of complexity, but it is desirable to re-save it later on a computer with an installed script.

Regarding what the script is doing.
The script scans the list of all text variables and searches for variables such as Running Header (Paragraph Style).
Then we compile a list of paragraphs with the appropriate headings in order to take, if necessary, the numbering of the paragraph, which would have been lost under standard processing.
Then the script scans all text frames on the master spreads and searches for markers of text variables and page numbers.
Such text frames are transferred to a special layer in order not to look for them every time.
We create another additional layer, on which we will copy the text frames from the first one.
Now we turn off the visibility for the first layer. For the second layer, we transform all text variables into plain text and slightly correct it if necessary.
We have preserved the integrity with the master spreads and did not break ties with them, but at the same time we got rid of the blocked text variable, which cannot be stylized as we would like.
Finally, the script controls the visibility of text frames for pages that are processed according to the rules mentioned at the very beginning.

# Supported Locales and Translation
For version 2021 there is only an English version of the interface localization. It should work with other locales.
Localization of the interface is planned in the near future.

# Known Issues

Now the reason for the failure to run the script on the Mac platform is being investigated. The script does not bind to system resources, consists of one file.
The problem of launching on locales other than English was resolved.
It is noticed that the script ceases to work stably when it is stored in binary form. Version 2021 will be open source.
