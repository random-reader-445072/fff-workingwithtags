# Second, A few basics

I want to touch on how to do a few things. Some of these will be used several times so I feel like it made sense to discuss them up front.

## Creating custom columns

We will be creating custom columns on almost every step. To create a custom column, click the “Preferences” button on the Calibre menu bar. When the Preferences window opens, on the top line (labeled “Interface”) click on the “Add your own columns” tile. When the “Add your own columns” window opens, click on the “+” icon on the right OR click on the “Add custom column” button at the bottom.

This is the window that will open to create a column.

<p align="center"><img src="../_attachments/Second-01-createcolumn.png" /></p>

For every custom column that you create, you will have to add a lookup name, a column heading, and choose the column type. Depending on the column type, you may have to enter other data also.

When you have added one or more custom columns, you will have to restart Calibre.

The <u>lookup name</u> is the name that Calibre and FFF will use to reference the column to send data to it. For example, if you use a lookup name of col_status, then when we send data to the column from the personal.ini, we will use \#col_status. (The # sign being the symbol used in FFF to denote the use of a column.)

The <u>column heading</u> is the name that will be used at the top of a column in Calibre as the title of the column.

The <u>column type</u> will be set based on the data we want to include. This could be integers (numbers), date, and various text type fields.

REMINDER: new columns will typically be added all the way on the right side of the Calibre view so you may have to scroll to the right to see them. You can drag columns to your preferred positions.


## Configure FFF UI

There will be a few times we will need to access the Configure FFF UI. Mostly to tell FFF what to do with some of the custom columns we are going to create.

If you checked the box in Configure FFF in the intro for “FanFicFare button opens menu?” then to access Configure FFF, click on the FanFicFare button in the Calibre menu and from the drop-down list, choose “Configure FanFicFare”.

<p align="center"><img src="../_attachments/Second-02-configFFF.png" /></p>

If you did not previously check the box for the “FanFicFare button opens menu?” option, then there will be a down arrow on the side of the FanFicFare button. When you click on the down arrow, you can then select “Configure FanFicFare”.

<p align="center"><img src="../_attachments/Second-03-alt-configFFF.png" /></p>


## Personal.ini

We will be adding multiple lines to the FFF personal.ini. To access the personal.ini, just like the Configure FFF steps above, click on the FFF button in the Calibre menu bar but choose “Edit personal.ini” instead. 

The personal.ini is made up of multiple sections such as [defaults], [epub], and [archiveofourown.org] (along with other sections for other fanfiction sites).

Within the sections there are settings that allow us to process the metadata from AO3 and other sites.

Some of the settings will support multiple lines. The example settings custom_columns_settings: and replace_metadata: will support multiple lines. Each line that goes with that setting will be indented by a space.

<p align="center"><img src="../_attachments/Second-04-personal.ini.png" /></p>

We will be adding data here multiple times. Almost all entries will be to the [archiveofourown.org] section since the focus of this guide is AO3.

**<font color="#ff0000">IMPORTANT:</font>** Please make sure the 5 keep_in_order lines seen in the example are in your personal.ini.

The other example lines (custom_columns_settings and replace metadata) will be discussed later.


## Hiding columns

Though we will be adding multiple columns, there are a few columns (both default and custom) you may wish to hide.

To hide a column, you can right click on the column header (the name of the column at the top) and choose “Hide column [name]”. Or, you can go to the Add your own columns dialog and view the list of columns. For each column, on the left side of the line there is a checkbox which indicates whether the column is displayed or not.

<p align="center"><img src="../_attachments/Second-05-hidecolumns.png" /></p>


## Tweaking book details view

Just like hiding columns, you may wish to hide some data from the book details view.

To do this, click on the Preferences button and choose the “Look & feel” tile on the top line.

When the “Look & feel” window opens, on the left side, choose the “Book details” section.

<p align="center"><img src="../_attachments/Second-06-bookdetails.png" /></p>

In the middle column, in the “Select displayed metadata” area, you can check or uncheck the boxes for the items you wish to see or hide in the book details view.


<hr class="colored-rule">

[Previous](First-starting-point.md) | [Table of Contents](ToC.md) | [Next](Third-AO3metadata.md)
