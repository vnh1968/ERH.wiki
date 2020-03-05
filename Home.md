# Welcome to the ERH wiki!
Extended Running Headers (ERH) is a startup script for Adobe InDesign CC (2017+).

Text variables used within Running Headers have the unpleasant property to block text in one unbreakable line. The locked text also cannot be properly styled.
If the original heading paragraph is numbered, the numbering in the text variable is lost.

The proposed script solves the problems listed above.

# Installation
To install the script you just need to unpack the archive ERH1335 into InDesign's Scripts folder. This will create a folder hierarchy that should not be broken. No script files should be copied outside the main ERH folder, even if it seems to you that this is incorrect.
After you unzip the script, you should restart the InDesign.

To Apple MAC users: The script was tested only on the MS Windows platform. Since there is no dependence on system resources, you can test the script on MacOs.

# How to Start
You do not have to change the usual working style with headlines. Everything that you did before - creating text variables and placing them in text frames on the master spreads, remains as before. The difference is in how running headers will appear on pages.

In the "**Type**" menu, select "**Extended Running Headers & Page Numbering**" and then select "**Start ERH with active document.**" Below in the menu there are three points of rules that can be used. If a rule is activated, it will become checked. 

# How to Cancel
To cancel the Script, use menu again. After that, the usual software functionality will return.

# What Should Be Foreseen 
It may be necessary to increase the height in text frames for running headers, since now the text is not blocked by a text variable and is placed freely.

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
Now we turn off visibility for the first layer. For the second layer, we transform all text variables into plain text and slightly correct it if necessary.
We have preserved the integrity with the master spreads and did not break ties with them, but at the same time we got rid of the blocked text variable, which cannot be stylized as we would like.
Finally, script controls the visibility of text frames for pages that are processed according to the rules mentioned at the very beginning.

# Supported Locales and Translation

Localization of the script is available only for localized versions of InDesign.
The script interface can be localized if desired. The default language is English. 
Ukrainian and Russian locales are also provided. 
To create another locale, you need to copy English one and rename a copy using standard codes for the language and country that are supported in InDesign:
- ERH_0.1.2-**en_US**.xml - for American English,
- ERH_0.1.2-**en_UK**.xml - for British English,
- ERH_0.1.2-**uk_UA**.xml - for Ukrainian localized version of InDesign,
- ERH_0.1.2-**ru_RU**.xml - for Russian localized version  of InDesign,...

The renamed file must be edited using any editor that supports working with XML files.

The specified files are in the "resources" folder.
Unnecessary files can be deleted (except English file - ERH_0.1.2-en_US.xml).

If you have the opportunity and desire to help with the localization of the interface, you can [send me the file](mailto:vnh1968@gmail.com)  ERH_0.1.2-**en_US**.xml for public placement, where **en_US** must be replaced by the appropriate locale name.

# Known Issues

If you are using a localized version of InDesign, there may be nuances with the display of menu items. If the interface labels are not localized according to the active locale, the English version is selected by default.
