# Welcome to the ERH wiki!
Extended Running Headers (ERH) is a startup script for Adobe InDesign CC (2017+).

Text variables used within Running Headers have the unpleasant property to block text on one line, because a text in variable cannot be divided into several lines. The locked text also cannot be properly styled.
If the original heading paragraph is numbered, the numbering in the text variable is lost.

The proposed script solves the problems listed above.

# Installation
To install the script you just need to unpack the archive into the Scripts folder of InDesign. This will create a folder hierarchy that should not be broken. No script files should be copied outside the main ERH folder, even if it seems to you that this is incorrect.
After you unzip the script, you should restart the InDesign.

To Apple MAC users: The script was tested only on the MS Windows platform. Since there is no dependence on system resources, you can test the script on MacOs.

# How to Start
You do not have to change the usual working style with headlines. Everything that you did before - creating text variables and placing them in text frames on the master spreads, remains as before. The difference is in how running headers will appear on pages.

In the "Type" menu, select "Extended Running Headers & Page Numbering" and then select "Start ERH with active document." Below in the menu there are three points of rules that can be used. If a rule is activated, it will become checked. 

# How to Cancel
To cancel the Script, use menu again. After that, the usual software functionality will return.

# What Should Be Foreseen 
It may be necessary to increase the height in text frames for running headers, since now the text is not blocked by a text variable and is placed freely.

# How to Make Line Breaks
We had to go to the trick and use the Non-joiner marker not by its primary purpose.

In the header, which is transferred to the Running Header, before the word you want to start a new line, just insert a Non-joiner.
This sign does not have a width at all, so its insertion will not affect the overall appearance.

