# Fifth, Words, chapters, status, and dates

Let’s start with a few simple ones like: Words, Chapters, Status, and the various dates (published, updated, packaged). These are easier to setup as they don’t require edits to the FFF personal.ini. You do not have to do all of these. It all depends on which columns you wish to have visible.

Create the custom columns that you wish to have visible.

| Lookup Name | Display Name | Type |
| --- | --- | --- |
|col_words|Words|Integers; Set “Format for numbers” to: {0:,}|
|col_chapters|Chapters|Text, column shown in the Tag browser|
|col_status|Status|Text, but with a fixed set of permitted values; Set “Values” to: Completed,In-Progress|
|col_pubdate|Published|Date (by default, dates will be displayed as dd MMM yyyy; change to your preference)|
|col_updated|Last Updated|Date|
|col_downloaded|Download Date|Date|

<br>
<br>

After the restart, drag your columns into your preferred order. Also, hide the Calibre default Date column (right click on the top of the column and choose “Hide column Date”.

> A note about dates: Calibre does contain 3 date columns by default. The first is shown as “Date” and records the date that the story is added to Calibre. The second is shown as “Published” and shows the year of publication. The third is shown as “Modified” and shows the date when changes have been made to the book entry. None of these 3 columns is user adjustable.

Next, we need to link the FFF data to the columns. Go to the “Custom Columns” tab in Configure FFF. Set the values for the columns as shown:

<p align="center"><img src="../_attachments/Fifth-01-column-mapping.png" /></p>
<br>

> Note: the “Created” option is the date shown on the titlepage as “Packaged” date. This is the date that FFF downloaded/created the epub.

Now, update the story using the saved metadata as shown previously. (FFF button > update existing fanfiction story > change update type to update from saved metadata column.)

Our columns will now look like this (depending on your preferred order):
<p align="center"><img src="../_attachments/Fifth-02-columnsview.png" /></p>

<br>
<br>

**Chapters option**

There is one option I want to mention when it comes to chapters. There is a way to display the chapters as x/y. Where x = the current number of chapters and y = the (planned) total number of chapters. So an in-progress story might display 7/10 and a completed story might display 10/10. This comes down completely to your own preference as to whether you wish to make the change or not.
<p align="center"><img src="../_attachments/Fifth-03-chapterslashtotal.png" /></p>

If you wish the chapters to display in this x/y syntax, first go back to Configure FFF > Custom Columns tab and set the option for the “Chapters(#col_chapters) back to blank/no entry.

Now, to send the alternate chapter display to the column, we will add a line to the personal.ini. Click the FFF button and choose “Edit personal.ini”. In the [archiveofourown.org] section, add the following lines:
<p align="center"><img src="../_attachments/Fifth-04-chapteraltmapping.png" /></p>

> Notes: if the first line, “custom_columns_settings:” already exists, only add the 2nd line underneath it; note the space at the beginning of the “chapterslashtotal” line because it is a dependent line/entry to the customs_columns_settings: line.

Finally, update the story using the “update from saved metadata” option and now the chapters will be displayed as x/y.
<p align="center"><img src="../_attachments/Fifth-05-chapterslashtotal-view.png" /></p>


<hr class="colored-rule">

[Previous](Fourth-see.md) | [Table of Contents](ToC.md) | [Next](Sixth-fandom-columns.md)
