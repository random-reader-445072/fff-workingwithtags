# Third, Capturing the raw AO3 metadata

There are 2 primary reasons for saving all AO3 metadata to Calibre. And both come down to availability. First, if a story disappears in the future, you have already saved all the metadata into Calibre and can manipulate it however you please. Second, if you want to change how tags and data are being processed, you can do so without having to “phone home” to AO3. The metadata is already in Calibre. Obviously, this is helpful if AO3 has any downtime also.

**Step 1**: Create a custom column

Create a custom column to hold the metadata. In my example, I use “fffmeta” as both the lookup name and column name. You can set this to your own preferences.

The column type should be: “Long text, like comments, not shown in the Tag browser”. Set “Interpret this column as:” to “Plain text”.

<p align="center"><img src="../_attachments/Third-01-fffmeta.png" /></p>

**Step 2**: Configure FFF (FanFicFare) to write to the \#fffmeta custom column

Now that we created the custom column to hold the AO3 metadata, we need to tell FFF to use it. Go to the “Custom Columns” tab in Configure FFF.

Look at the bottom of the page for the following section and make sure the box for “Allow custom_columns_settings from personal.ini to override” is CHECKED. Also, set the “Saved Metadata Column:” to the name of the \#fffmeta column. If you chose a different name, make sure to select whatever name that was.

<p align="center"><img src="../_attachments/Third-02-fffmeta-in-fff.png" /></p>

**Step 3**: Updating fields from the saved metadata

<u>New downloads</u> will save the metadata to the \#fffmeta column automatically.

For <u>stories that you have downloaded previously, before creating the fffmeta column</u>, you may wish to update them from AO3 so that the metadata is added to Calibre. Select the story or stories (not too many at once!) and click on the FFF button and select “Update existing fanfiction books”.

In the new window that opens, titled “Update Existing List”, change the “Update Mode:” to “Update Calibre Metadata from Web Site”. FFF will contact AO3 and download just the metadata which will be saved to the \#fffmeta column.

<p align="center"><img src="../_attachments/Third-03-update.png" /></p>

After the \#fffmeta column is added, it will initially display in your Calibre view. However, it is not truly useful in the column view (as it holds so much text). This is one of the columns that I do hide.

Even though the column is hidden from view, it still exists and the AO3 data will still be sent to it for our use.

<p align="center"><img src="../_attachments/Third-04-fffmeta-in-calibre-view.png" /></p>

Now, that we are able to save the AO3 metadata for each book we can proceed to customizing our display columns.

Note: I also hide the \#fffmeta column from the book details view. See above on hiding columns from the book details view.

The data is still viewable in the book record. Right click on the story and choose “Edit metadata > Edit metadata individually”. When the book record opens, click on the “Custom metadata” tab. The \#fffmeta column and the contents will be there.

<p align="center"><img src="../_attachments/Third-05-fffmeta-code.png" /></p>

## Going forward

For <u>stories where the \#fffmeta has now been downloaded</u>, as you make changes in this guide, adding the custom columns, you will need to follow the same initial step of clicking on the FFF button and choosing “Update existing fanfiction book”. This time you will change the “Update Mode” to “Update Calibre Metadata from Saved Metadata Column.”

<p align="center"><img src="../_attachments/Third-06-update-column.png" /></p>

The book will update and process the changes based on your configuration changes. Examples of this later.


<hr class="colored-rule">

[Previous](Second-basics.md) | [Table of Contents](ToC.md) | [Next](Fourth-see.md)

