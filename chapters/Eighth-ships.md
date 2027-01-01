# Eighth, Displaying platonic and romantic ships

Similarly to fandoms, we can display a list of all tagged relationships. We can also separate romantic (name/name) and platonic (name & name) relationships. We can also create a column to display only the primary romantic (or platonic) relationship.

## Ships: creating a custom column to display all relationships tagged by AO3

This first column will be to display all relationships tagged on AO3, similar to the AO3 Fandoms column. Like that one, we will likely also hide this column eventually but the data can be nice to have.

Create a new custom column. Lookup name: col_ao3_relationships; column heading: AO3 Relationships; type: comma separated text, like tags…

> Note: the “Relationships” or “Ships” data comes only from those named in the AO3 “Relationships” data. If the author tagged other relationships in the Genre or Freeformtags data, these will not be captured.

After the restart, on the FFF Custom Columns tab, set the AO3 Relationships column to “Relationships”.

On a new download or if you update from saved metadata, the Relationships data will now be pushed to this column.

<p align="center"><img src="../_attachments/Eighth-01-ao3ships.png" /></p>

## Ships: Separating romantic and platonic

In this section we will be separating romantic pairings from platonic (friends) pairings. These are defined by the use of “/” vs “&” symbols. For example: Jane/Adam = romantic while Jane & Adam = platonic. These are OPTIONAL. You do not have to do these if you don’t want to view them. Also, it is possible to do a “main ship” column without these 2 columns. So, these two columns are completely optional.

**Columns:**

Create 2 more columns, one for romantic ships and one for platonic.

<p align="center"><img src="../_attachments/Eighth-02-rompaircol.png" /></p>
<p align="center"><img src="../_attachments/Eighth-03-platpaircol.png" /></p>

Finish with the normal restart of Calibre.

The data for these columns will once again come completely from personal.ini so we cannot set the data for them from Configure FFF.

**Data:**

Click the FFF button and choose edit personal.ini.

First, add new entries to the previously used “add_to_extra_valid_entries:” line. I am calling them fff_romantic and fff_platonic.

<p align="center"><img src="../_attachments/Eighth-04-addvalid.png" /></p>

Second, add the lines to define and set the data for ao3_romantic and ao3_platonic.

<p align="center"><img src="../_attachments/Eighth-05-includeorder.png" /></p>

Third, we have to define that romantic pairs will have a “/” while platonic will have a “&”. This is how we know which are which. So we will be adding a new line to the personal.ini, still in the [archiveofourown.org] section.

The setting we are adding is: include_metadata_pre: and we will have 2 lines under it.

<p align="center"><img src="../_attachments/Eighth-06-splitondivider.png" /></p>

> <font color="#0070c0">Info: So what is going on here?</font>
> 
> <font color="#0070c0">Some of this is similar to what we did with fff_shortfan. In the first picture, in the add_to_extra_valid_entries line, we are defining that 2 new data sets exist. 
> 
> The include_in_fff_romantic/platonic lines tell FFF that these data sets will use the “ships” metadata. 
> 
> The keep_in_order_fff_romantic/platonic lines tell FFF to keep the data in AO3’s original order while we are using it.</font>
> 
> <font color="#0070c0">Finally, the include _metadata_pre lines tell FFF that fff_romantic values will include strings that contain “/” and fff_platonic values will include “&”.</font>
<br><br>
Fourth, we add the lines to send the fff_romantic and fff_platonic data to our custom_columns_settings.

<p align="center"><img src="../_attachments/Eighth-07-custcolset.png" /></p>

Do you see something weird there? Yes. There are two lines for \#col_romantic. In the first line we are sending the literal string “No romantic pairings” to the column. In the second line we are sending the fff_romantic data to the column. Why do this?

Maybe it is a gen fic. That is, maybe there are no romantic pairings. If there are no romantic “/” pairings, then without the “No romantic pairings” line, the column would simply be blank. And that is completely fine. Nothing wrong with an empty entry.

By including the “No romantic pairings” line, we will now have an entry in the Tag browser for “No romantic pairings”. And, if there ARE romantic pairings, then the 2nd line, fff_romantic=>#col_romantic, overrides the No romantic pairings data.

The “No romantic pairings” line is completely optional. You can omit it or you can change the string you wish to use, ie. “Gen fic”.

You can do something similar for the platonic data as well. It is rarer that there are no platonic entries, but it can happen. If you wish to have text defined for if that happens, add a “No platonic pairs”=>#col_platonic entry ahead of the “fff_platonic=>#col_platonic” line.

With all the entries made, a new download or updating an existing story from saved data might look like:

<p align="center"><img src="../_attachments/Eighth-08-results.png" /></p>

Again, I personally usually hide these columns from my main view. Instead, I display only the next column we will discuss…the main ship.

## Ships: Listing Only the primary ship

And we are nearing the end. This is the last major column I will illustrate. In most cases, I don’t care about secondary or other side relationships. Only the primary ship. This is how I created a column to only display the primary ship.

One more time, one more custom column.

<p align="center"><img src="../_attachments/Eighth-09-mainshipcol.png" /></p>

Next we define the data in the personal.ini, like above.

<p align="center"><img src="../_attachments/Eighth-10-mainshipvalid.png" /></p>
<p align="center"><img src="../_attachments/Eighth-11-mainshipinclude.png" /></p>

We also have to add a line to the include_metadata_pre: setting for fff_mainship:
<p align="center"><img src="../_attachments/Eighth-12-divider.png" /></p>

A new line is also necessary for this data. To this point, the data in fff_mainship is identical to the data in fff_romantic. But we want only the FIRST value to be displayed.  So we will add the following setting and line:

<p align="center"><img src="../_attachments/Eighth-13-mainshiplist.png" /></p>

<hr>
<font color="#0070c0">Info: How this works.</font>
<br><br>
<font color="#0070c0">First, we are specifying to evaluate the fff_mainship data in a list format. Then we are defining our pattern for matching. (.+?) = capturing a group that contains any character repeated at least once; (?:\, .*) = a non-capturing group (ie., we don’t want it) that starts with a comma (preceded by the \ since “,” is a special character) followed by a space and then any character repeated any number of times.</font>
<br><br>
<font color="#0070c0">Example: let’s say our list (which still includes all romantic ships at this point) is this: Buffy/Angel, Willow/Oz, Xander/Cordelia, Willow/Tara</font>
<br><br>
<font color="#0070c0">Our capturing group (.+?) = Buffy/Angel and our non-capturing group (?:\, .*) = , Willow/Oz, Xander/Cordelia, Willow/Tara. This is because our non-capturing group, the data we don’t want, will start with the first “,” found.</font>
<br><br>
<font color="#0070c0">Finally, the => \1 says we are replacing the entire original data of fff_mainship with just the first captured group, ie., Buffy/Angel.</font>
<hr>

And finally we add lines to the custom_columns_settings for fff_mainship.

<p align="center"><img src="../_attachments/Eighth-14-mainshipcuscol.png" /></p>

The “No main pair” line is optional, just like “No romantic pairings” above. Without that line, if there is no main pair, ie., if it was a gen fic with no romantic pairings, then the line will just be empty.

The final result when you download books or updated from saved metadata should, hopefully, look like this.

<p align="center"><img src="../_attachments/Eighth-15-mainshipresultts.png" /></p>

You should see only “&” relationships in the Platonic column and only “/” relationships in the Romantic column, and only the main ship in the Main Ship column. (Remember, the Main Ship entry is the first ship tagged/listed on AO3. But that same ship may not be first in the Romantic column since those entries get alphabetized when being written to Calibre.)

As mentioned, I personally hide the Platonic and Romantic columns and only display the Main Ship. But the columns are there if I want them.

<br><br><br>
And…Wow. Done. Didn’t expect to do all this, but hopefully it is helpful.
.

.

.
Wait….One more thing…

Like with fandom names (ie., Harry Potter – J. K. Rowling -> Harry Potter), we can also change or manipulate character names or ships strings.

For example, perhaps you have the ship “Loki/Tony Stark” but perhaps your preference is to have Tony’s name first. We can do that. In the replace_metadata: section, where we made the entries for changing fff_shortfan, we can also add lines to change the ship name. This example would be:

fff_romantic,fff_mainship=>\^Loki\/Tony Stark\$=>Tony Stark/Loki

<p align="center"><img src="../_attachments/Eighth-16-manipulateships.png" /></p>

We specify both fff_romantic and fff_mainship at the beginning since the romantic pairings could appear in both data sets. Then we look for the string “Loki/Tony Stark” but remember that “/” is a special character so we use the “\” in front of it.

<p align="center"><img src="../_attachments/Eighth-17-mainshipresults.png" /></p>

You see that the original string (from the raw AO3 data in AO3_ships, displayed as AO3 Relationships) is Loki/Tony Stark. But our edit for ao3_romantic and ao3_mainship now displays Tony Stark/Loki.

You can also change a ship name to a nickname. For example, Kate Beckett/Richard Castle could become Caskett.

fff_romantic,fff_mainship=>\^Kate Beckett\/Richard Castle\$=>Caskett

<br><br>
Now...really...<font color="#ff0000">THE END</font>


<hr class="colored-rule">

[Previous](Seventh-modify-fandoms.md) | [Table of Contents](ToC.md) | [Next](Appendix.md)
