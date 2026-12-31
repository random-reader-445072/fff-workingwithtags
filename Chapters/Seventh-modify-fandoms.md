Now we get to the most complicated parts. That of actually setting up the personal.ini to start modifying the fandom names.

## Create another custom column

I am using a lookup name of col_shortfandom with a column heading of “Short Fandom Names” and a column type of: Comma separated text, like tags… This is the column that will hold our modified names.

<p align="center"><img src="../_attachments/Seventh-01-customcolumn.png" /></p>

## Setting up a data field in the personal.ini

Open the personal.ini for editing (FFF button > edit personal.ini).

We need to create and define a new data field. The name of this data field is used within personal.ini to gather the data. I am using the label: fff_shortfan.

Add the following lines to the personal.ini under the [archiveofourown.org] section.

1.    Create or add to the “add_to_extra_valid_entries:” setting. Note that a comma is necessary in front of the first entry.
<p align="center"><img src="../_attachments/Seventh-02-personalini.png" /></p>
2.    Add the following lines to define that fff_shortfan will contain “fandoms” data.
<p align="center"><img src="../_attachments/Seventh-03-personalini.png" /></p>
3.    Add a line for fff_shortfan to the custom_columns_settings: lines. This tells FFF to send the data to the custom column we created. Note it goes under the (optional) chapter entry from above and remains indented by one space. (If you opted not to do the chapter x/y option, then fff_shortfan will be your first entry here.)
<p align="center"><img src="../_attachments/Seventh-04-custcolumnset.png" /></p>

**Reminder:** Please verify that your personal.ini has the 5 “keep_in_order” lines noted as <font color="#ff0000">IMPORTANT</font> back in the second section entry about the personal.ini.

<br><br><br>

## Creating the lines to rename the fandoms

Now we get to the fun part. Renaming fandoms. For example:

| AO3 original data | Possible Rename |
| --- | --- |
|Harry Potter – J. K. Rowling|Harry Potter|
|Star Wars Prequel Trilogy|Star Wars|
|Star Wars: The Clone Wars (2008)|Star Wars|
|Hunger Games Series – All Media Types|The Hunger Games|


For each fandom we want to rename, we will add a line to the personal.ini. In the [archiveofourown.org] section, we will have a line “replace_metadata:” followed by the lines to manipulate fandom names.
<p align="center"><img src="../_attachments/Seventh-05-repmetapi.png" /></p>

> Note: the 2nd line has a space at the start. That is because it is a sub-line or part of the replace_metadata: function. Any of the lines for changing the fandom names in this and subsequent examples must have that space at the beginning of the line.

These lines are a version of regular expressions, regex. Regex searches for pattern matches using sequences of characters. In these lines, we are saying that for our data value of fff_shortfan, search for a string that starts with “Percy Jackson” followed by any characters, and replace that string with our defined value.

> <font color="#548dd4">**Information**: Let’s talk a minute about the contents of these strings. What does the “^” and the “.*$” do? Why are they there?</font>
<font color="#548dd4">> </font>
<font color="#548dd4">> The “^” indicates the start of a string. We are telling FFF that we are looking for a category that literally starts with “Harry Potter”. Exactly. Including capitalization.</font>
<font color="#548dd4">> </font>
<font color="#548dd4">> The “.*” indicates that after our initial string we are looking for any character (except a line end) repeated any number of times. After the string “Harry Potter” we might have 1 character or we might have 100 characters, of any kind, and we would still match any category that starts with “Harry Potter”.</font>
<font color="#548dd4">> </font>
<font color="#548dd4">> The $ is an end of string marker.</font>
<font color="#548dd4">> </font>
<font color="#548dd4">> There are other operators that can be used. You can choose to search for “Harry Potter” anywhere in a string instead of at the start. But for many of the fandom tags on AO3, the beginning of the string is predictable. Not always, as an author might make a typo, or skip capitalization, etc. But many of them are predictable.</font>

Depending on how many fandoms you read in, and how many fandom names you want to change, you could end up with quite a lot of entries. And just when you think you have them locked down, you will always find a story where the author surprises you with a new variation, lack of capitalization, or just typos!

### Other expression options

In the example above, our matching string was very simple. Because the primary Harry Potter fandom name starts with the words “Harry Potter” it makes sense to search for those words at the start.

Let’s look at another fandom, Marvel. Marvel has many associated fandoms and 9 times out of 10, there will be additional fandom names attached to a story.

The word Marvel may be at the start of the fandom tag, (ie., Marvel Cinematic Universe or Marvel (Movies) or Marvel (Comics)) or the word Marvel may be in the middle or end (ie., The Avengers (Marvel Movies)).

If we use a string like our first examples, “fff_shortfan=>^Marvel.*$=>MCU”, then we would match “Marvel Cinematic Universe” or “Marvel (Movies)” but we would NOT match “The Avengers (Marvel Movies)”.

There is an option to search for “Marvel” anywhere in a string. In such a case, it would match “Marvel Cinematic Universe” and “Marvel (Comics)” and “Iron Man (Marvel Comics). Sounds great, right?

Not so fast.

The problem is that depending on your other fandoms, if the string “Marvel” is found, it might change the tag to MCU when it is not part of MCU. For example, what if you read in “The Marvelous Mrs. Maisel (TV)” fandom. If you search on the string “Marvel” anywhere in the tag, instead of only the beginning, you might inadvertently change “The Marvelous Mrs. Maisel (TV)” to “Marvel Cinematic Universe”. Oops!
<p align="center"><img src="../_attachments/Seventh-06-Marvel-test.png" /></p>

An alternative in the case of Marvel is to use 2 lines; both our normal line for anything that starts with “Marvel”, along with a line that searches for “(Marvel” anywhere in the string.

<p align="center"><img src="../_attachments/Seventh-07-regex.png" /></p>

The first line will match any fandom tags that start with the word Marvel. The second line will match any fandom tags that contain (Marvel. The opening parenthesis helps us in this case because few (if any) other fandoms will have a parenthesis with the word Marvel (or any word starting with Marvel).

> Note: the “(“ is considered a special character and we must precede it with a “\”. In that line we have: ^ = start of line; .* for any characters before our specified string; \ to define that the next character is special; (Marvel = the string we wish to search for; .* for characters after our string; $ for end of line.

Another option is to use one of the following strings:
fff_shortfan=>\^\.\*Marvel\\s\.\*\$=>MCU
OR
fff_shortfan=>\^\.\*Marvel\\b\.\*\$=>MCU <br>

These strings will match both the names that start with Marvel and that have Marvel in the middle or end AND it will only match the word: Marvel; it will not match “Marvelous”.

The \s option looks for the string Marvel followed by any whitespace character, like a space. The \b option looks for the string Marvel with a word boundary. You can also combine those options using ^.*Marvel[\s\b].*$. The [\s\b] will look for either \s or \b following the string: Marvel.

Depending on your fandoms, if no others have the word “Marvel” in them, this single line would be valid instead of using the 2 initial lines.

Basically, you need to keep in mind all the fandoms you like to read in and not just the fandom you are trying to manipulate at the moment.

<u>In short, taking the time to set up a few more specific lines is usually the better option compared to trying to cram too much into one line and accidentally matching other fandoms.</u>

### Capitalization

You will definitely run into situations where capitalization is not consistent. There is something you can do about that. As an example, a primary tag might be “Captain America” but an author may have used “captain america”. The expression to capture both options would be: fff_shortfan=>\^[Cc]aptain [Aa]merica.*$=>MCU

The [Cc] specifies that either character is acceptable in that location. Likewise, you could do: fff_shortfan=>\^[Mm]arvel.*$=>MCU

<br><br>

### Combining multiple fandom names into one

Let’s look at a Star Wars story. On AO3, there are 4 different fandom names, but all of them begin with the string “Star Wars”.
<p align="center"><img src="../_attachments/Seventh-08-starwarsraw.png" /></p>

My preference is to combine them all into just one entry of “Star Wars”. To do so, add the line fff_shortfan=>\^Star Wars\.\*\$=>Star Wars to the replace_metadata: area.

When multiple tags are converted into the same name, that name is only displayed once. It is not duplicated. We do not get: Star Wars, Star Wars, Star Wars, Star Wars. Instead, the display is only: Star Wars.

**Marvel:** This is one of those fandoms where you will likely end up with multiple…MULTIPLE…entries. I like to group everything as MCU. But that is personal preference. You may want to split things into Marvel (Movies) and Marvel (TV) and Marvel (Comics). Samples of my lines will be at the end of this document.

**The Hunger Games:** A quick search shows at least 10 major fandom names for The Hunger Games and there are certainly other secondary names. How you group them is up to you. But let’s walk through some options. Here’s a list of the 10 fandom tags I found.

> Hunger Games Series – All Media Types
> Hunger Games Trilogy – Suzanne Collins
> The Hunger Games (Movies)
> The Hunger Games: Sunrise on the Reaping
> The Hunger Games (Books)
> The Hunger Games (Movies) RPF
> The Ballad of Songbirds and Snakes – Suzanne Collins
> The Ballad of Songbirds and Snakes (Movie 2023)
> The Ballad of Songbirds and Snakes – Fandom
> Sunrise On The Reaping – Suzanne Collins

It is personal preference as to whether to keep Sunrise on the Reaping and Ballad of Songbirds and Snakes as their own tags or whether to group everything under one tag, The Hunger Games. My personal preference is to group them all together.

The first 6 tags all contain the phrase “Hunger Games”. Unlike the word Marvel, the phrase “Hunger Games” is less likely to show up in other fandoms. So, it is safer to search for the phrase “Hunger Games” anywhere. Therefore, our string would look like: fff_shortfan=>\^\.\*Hunger Games\.\*$=>The Hunger Games.

To match the next 3 entries, for Ballad of Songbirds, the following string should work: fff_shortfan=>\^The Ballad of Songbird\s.\*$=>The Hunger Games.

Finally, to match the final entry, Sunrise on the Reaping, use: fff_shortfan=>\^\.\*Sunrise \[Oo]n \[Tt]he Reaping\.\*$=>The Hunger Games.

Here’s where the replace_metadata: currently stands:

<p align="center"><img src="../_attachments/Seventh-09-repmeta.png" /></p>

> (NOTE: Lines that begin with ## are comment lines. These allow you to make notes for yourself.)

After downloading a new story or updating an existing story from the saved metadata, here’s how things are looking so far!
<p align="center"><img src="../_attachments/Seventh-10-currentview.png" /></p>

As I mentioned earlier, I often hide the AO3 fandoms column (#col_ao3_fandoms) since the short names column is much cleaner/simpler/nicer to view!
