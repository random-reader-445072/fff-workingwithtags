### The personal.ini as of the end of this guide

[defaults]<br>
use_camoufox:true<br>
do_camoufox_warmup:true
<br>
<br>
[epub]
<br><br>
[archiveofourown.org]<br>
\## Camoufox settings<br>
username:xxxxxxxx<br>
password:yyyyyyyy<br>
always_login:true<br>
is_adult:true<br>
slow_down_sleep_time:4<br>
<br>
\## extra_valid_entries<br>
\## I prefer to remove some from the default<br>
\## I don't really care about the kudos, hits, bookmarks, etc.<br>
\## removed kudos, hits, bookmarks, collections, collectionsURL,<br>
\## collectionsHTML, bookmarked, bookmarktags, bookmarksummary,<br>
\## bookmarkprivate, bookmarkrec, subscribed, markedforlater,<br>
\## restricted<br>
extra_valid_entries:fandoms, freeformtags, freefromtags, ao3categories, chapterslashtotal, chapterstotal, byline, subscribed, markedforlater, restricted, series00, series01, series02, series03, series00Url, series01Url, series02Url, series03Url, series00HTML, series01HTML, series02HTML, series03HTML
<br><br>
\## AO3 allows users to archive stories they didn't write in certain<br>
\## cases.  These are indicated by showing a byline such as:<br>
\## 'Orig Author [archived by Archivist Author]'<br>
\## If use_archived_author is set true (and there's only one author<br>
\## listed), author will be set to 'Orig Author' instead of 'Archivist<br>
\## Author'.  authorUrl will still point to the Archivist Author's page.<br>
use_archived_author:true<br>
<br>
\## CUSTOM COLUMNS SETTINGS<br>
custom_columns_settings:<br>
 chapterslashtotal=>#col_chapters<br>
 fff_shortfan=>#col_shortfandom<br>
 "No romantic pairings"=>#col_romantic<br>
 fff_romantic=>#col_romantic<br>
 fff_platonic=>#col_platonic<br>
 "No main pair"=>#col_mainship<br>
 fff_mainship=>#col_mainship<br>

\## keep values in order for the titlepage
keep_in_order_characters:true
keep_in_order_genre:true
keep_in_order_category:true
keep_in_order_fandoms:true
keep_in_order_ships:true

\## add data sets
add_to_extra_valid_entries:,fff_shortfan,fff_romantic,fff_platonic,fff_mainship

\## SETUP fff_shortfan
include_in_fff_shortfan:fandoms
keep_in_order_fff_shortfan:true

\## SETUP fff_romantic and fff_platonic
include_in_fff_romantic:ships
include_in_fff_platonic:ships
keep_in_order_fff_romantic:true
keep_in_order_fff_platonic:true

\## SETUP fff_mainship
include_in_fff_mainship:ships
keep_in_order_fff_mainship:true

\## Definine ship dividers
include_metadata_pre:
 fff_romantic=~/
 fff_platonic=~&amp;
 fff_mainship=~/
 
\## add to replace metadata
add_to_replace_metadata:
 fff_mainship_LIST=>\^\(\.+?)\(?:\, \.\*\)\$=>\\1

\## replace_metadata
replace_metadata:
\## PUBLISHER
 publisher=>\^archiveofourown.org\$=>AO3 by FFF
\## PERCY JACKSON
 fff_shortfan=>\^Percy Jackson\.\*\$=>Percy Jackson
\## HARRY POTTER
 fff_shortfan=>\^Harry Potter\.\*\$=>Harry Potter
 fff_shortfan=>\^Fantastic Beasts\.\*\$=>Harry Potter
\## MARVEL
 fff_shortfan=>\^Marvel\.\*\$=>MCU
 fff_shortfan=>\^\.\*\(Marvel\.\*\$=>MCU
 fff_romantic,fff_mainship=>\^Loki\/Tony Stark$=>Tony Stark/Loki
\# fff_shortfan=>\^\.\*Marvel[\s\b]\.\*\$=>MCU
 fff_romantic,fff_mainship=>\^Loki\/Tony Stark$=>Tony Stark/Loki
 fff_shortfan=>\^[Cc]aptain [Aa]merica\.\*\$=>MCU
 fff_shortfan=>\^The Avengers\.\*\$=>MCU
 fff_shortfan=>\^Avengers\.\*\$=>MCU
 fff_shortfan=>\^Thor\.\*\$=>MCU
 fff_shortfan=>\^Iron Man\.\*\$=>MCU
 fff_shortfan=>\^Black Panther\.\*\$=>MCU
 fff_shortfan=>\^Shang-Chi\.\*\$=>MCU
 fff_shortfan=>\^Black Widow\.\*\$=>MCU
 fff_shortfan=>\^Doctor Strange\.\*\$=>MCU
 fff_shortfan=>\^Deadpool\.\*\$=>MCU
 fff_shortfan=>\^Hulk\.\*\$=>MCU
 fff_shortfan=>\^Ant-Man\.\*\$=>MCU
 fff_shortfan=>\^Spider\.\*\$=>MCU
 fff_shortfan=>\^Invaders \(Marvel\)$=>MCU
 fff_shortfan=>\^Loki\.\*\$=>MCU
 fff_shortfan=>\^Thunderbolts\.\*\$=>MCU
 fff_shortfan=>\^WandaVision\.\*\$=>MCU
 fff_shortfan=>\^Hawk[Ee]ye\.\*\$=>MCU
 fff_shortfan=>\^The Falcon and the Winter Soldier\.\*\$=>MCU
 fff_shortfan=>\^Captain Marvel\.\*\$=>MCU
 fff_shortfan=>\^Guardians of the Galaxy\.\*\$=>MCU
 fff_shortfan=>\^Agent Carter\.\*\$=>MCU
 fff_shortfan=>\^Agents of S\.\*\$=>MCU
 fff_shortfan=>\^The Incredible Hulk\.\*\$=>MCU
 fff_shortfan=>\^The Incredible Marvel\.\*\$=>MCU
 fff_shortfan=>\^The Defenders\.\*\$=>MCU
 fff_shortfan=>\^Daredevil\.\*\$=>MCU
 fff_shortfan=>\^Marvel Avengers Movies Universe$=>MCU
 fff_shortfan=>\^marvel movies\.\*\$=>MCU
 fff_shortfan=>\^the avengers 2012$=>MCU
 fff_shortfan=>\^Tasertricks\.\*\$=>MCU
 fff_shortfan=>\^Wintershock\.\*\$=>MCU
 fff_shortfan=>\^Winter Soldier\.\*\$=>MCU
 fff_shortfan=>\^MCU$=>MCU
 fff_shortfan=>\^Romanogers\.\*\$=>MCU
 fff_shortfan=>\^the winter soldier\.\*\$=>MCU
 fff_shortfan=>\^What If\.\*\$=>MCU
 fff_shortfan=>\^wintershieldshock\.\*\$=>MCU
 fff_romantic,fff_mainship=>Phil Coulson\/Darcy Lewis=>Darcy Lewis/Phil Coulson
\## STAR WARS
 fff_shortfan=>\^[Ss]tar [Ww]ars\.\*\$=>Star Wars
 fff_shortfan=>\^The Force Awakens\.\*\$=>Star Wars
 fff_shortfan=>\^The Last Jedi$=>Star Wars
 fff_shortfan=>\^Reylo\.\*=>Star Wars
 fff_shortfan=>\^\#Reylo\.\*=>Star Wars
 fff_romantic,fff_mainship=>Rey\/Ben\.\*=>Rey/Kylo Ren|Ben Solo
 fff_romantic,fff_mainship=>Kylo Ren\/Rey=>Rey/Kylo Ren|Ben Solo
\## THE HUNGER GAMES
 fff_shortfan=>\^\.\*Hunger Games\.\*\$=>The Hunger Games
 fff_shortfan=>\^The Ballad of Songbirds\.\*\$=>The Hunger Games
 fff_shortfan=>\^\.\*Sunrise [Oo]n [Tt]he Reaping\.\*\$=>The Hunger Games
\## STAR TREK
 fff_shortfan=>\^Star Trek 2009$=>Star Trek (Kelvin)
 fff_shortfan=>\^Star Trek: Alternate Original\.\*\$=>Star Trek (Kelvin)
 fff_shortfan=>\^Star Trek AOS$=>Star Trek (Kelvin)
 fff_shortfan=>\^Star Trek Reboot$=>Star Trek (Kelvin)
\## JANE AUSTEN
 fff_shortfan=>\^Sanditon\.\*\$=>Austen: Sanditon
 fff_shortfan=>\^AUSTEN Jane\.\*\$=>Austen:
 fff_shortfan=>\^Emma - Jane Austen$=>Austen: Emma
 fff_shortfan=>\^Emma \(2020\)$=>Austen: Emma
 fff_shortfan=>\^Emma \(TV 2009\)$=>Austen: Emma
 fff_shortfan=>\^Sense and Sensibility\.\*\$=>Austen: Sense and Sensibility
\## DCU
 fff_shortfan=>\^Batman\.\*\$=>DCU
 fff_shortfan=>\^DCU Anim\.\*\$=>DCU
 fff_shortfan=>\^Justice League\.\*\$=>DCU
 fff_shortfan=>\^DC Extended\.\*\$=>DCU
 fff_shortfan=>\^Arrow \(TV\.\*\$=>DCU
 fff_shortfan=>\^Batwoman\.\*\$=>DCU
 fff_shortfan=>\^Harley Quinn\.\*\$=>DCU
 fff_shortfan=>\^Supergirl\.\*\$=>DCU
 fff_shortfan=>\^The Flash \(TV\.\*\$=>DCU
 fff_shortfan=>\^Wonder Woman\.\*\$=>DCU
 fff_shortfan=>\^DC's Legends\.\*\$=>DCU
 fff_shortfan=>\^Titans \(TV\.\*\$=>DCU
 fff_shortfan=>\^Superman\.\*\$=>DCU
 fff_shortfan=>\^DC Animated\.\*\$=>DCU
 fff_shortfan=>\^World's Finest\.\*\$=>DCU
 fff_shortfan=>\^DCU \(Comics\)$=>DCU
\## OTHER FANDOMS
 fff_shortfan=>\^Bridgerton\(\.\*)=>Bridgerton Series
 fff_shortfan=>\^Biohazard\(\.\*)=>Resident Evil
 fff_shortfan=>\^Resident Evil\(\.\*)=>Resident Evil
 fff_shortfan=>\^Alpha and Omega - Patricia Briggs=>Alpha and Omega (Patricia Briggs)
 fff_shortfan=>\^Mercy Thompson Series\.\*=>Mercy Thompson (Patricia Briggs)
 fff_shortfan=>\^Stephanie Plum\.\*=>Stephanie Plum (Janet Evanovich)
 fff_shortfan=>\^Buffy the Vampire\.\*\$=>Buffy the Vampire Slayer
 fff_shortfan=>\^North and South - Elizabeth Gaskell\.\*\$=>Gaskell: North & South
 fff_shortfan=>\^Pirates of the Carib\.\*\$=>Pirates of the Caribbean
 fff_shortfan=>\^The Last of Us\.\*\$=>The Last of Us
 fff_romantic,fff_mainship=>Richard Carlisle\/Mary Crawley=>Mary Crawley/Richard Carlisle
 fff_romantic,fff_mainship=>Simon Basset\/Daphne Bridgerton=>Daphne Bridgerton/Simon Basset
 fff_romantic,fff_mainship=>\^Kate Beckett\/Richard Castle$=>Caskett
 fff_shortfan=>\^Doctor Who\.\*\$=>Doctor Who
 fff_shortfan=>\^Game of Thrones\.\*\$=>GoT
 fff_shortfan=>\^\.\*Song of Ice and Fire\.\*\$=>GoT
 fff_shortfan=>\^House of the Dragon\.\*\$=>GoT
 fff_shortfan=>\^Chronicles of Narnia\.\*\$=>Chronicles of Narnia
 fff_shortfan=>\^The Vampire Diaries\.\*\$=>The Vampire Diaries
 fff_shortfan=>\^The Originals \(TV\)$=>The Vampire Diaries
 fff_shortfan=>\^Legacies \(TV 2018\)=>The Vampire Diaries
\## LORD OF THE RINGS
 fff_shortfan=>\^The Lord of the Rings\.\*\$=>LotR
 fff_shortfan=>\^The Hobbit\.\*\$=>The Hobbit
\## TEST FOR OTHERS
 fff_shortfan=>\^Avatar\: The Last Airbender$=>ATLA
 fff_shortfan=>\^\.\*Hero Academia\.\*\$=>My Hero Academia
\# fff_shortfan=>陈情令 \| The Untamed\(\.\*)=>MZDS3
\# fff_shortfan=>魔道祖师 - 墨香铜臭 \| Módào Zǔshī - Mòxiāng Tóngxiù=>MZDS4
 fff_shortfan=>\^Twilight Series\.\*\$=>Twilight Series
 fff_shortfan=>\^Twilight \(Movies\.\*\$=>Twilight Series
 fff_shortfan=>\^더 게이머 \| The Gamer\.\*\$=>The Gamer
 fff_shortfan=>\^\.\*Solo Leveling\.\*\$=>Solo Leveling
\## ----------- GENERAL STUFF
 characters=>\^OC(s|)$=>Original Character(s)
 characters=>\^OFC(s|)$=>Original Female Character(s)
 characters=>\^OMC(s|)$=>Original Male Character(s)
 characters=>\^Original \(\.\*)Character(\(s\)|s|)\.\*\$=>Original Character(s)
\# category=> (- All Media Types|- Fandom|\(Movies\)|\(Movie [0-9]+\)|\(Comics\)|\(TV\))$=>
 characters=>\(mentions of\) =>
 characters=> \([Ch]haracter\)=>
 characters=> ?\((cameo|briefly|if you squint|sort of)\)=>
 characters=> - Character=>
 characters=>\^Other mentions$=>
\## replace orphan_account author links with one that works.
 authorUrl=>(/users/orphan_account)/pseuds/\.\*\$=>\1


## More replace_metadata: samples

I am not going to “discuss” these, but just listing some of these other examples. Some of these are already in my personal.ini as above but were not discussed in the sections on changing fandom names, etc. Some of these I have not tested extensively; they were quickly done for other users to try. Remember…you can change them to your own preferences.

 publisher=>\^archiveofourown.org$=>AO3 by FFF
 fff_shortfan=>\^Avatar\: The Last Airbender$=>ATLA
 fff_shortfan=>\^\.\*Hero Academia\.\*\$=>My Hero Academia
 fff_shortfan=>陈情令 \| The Untamed(\.\*)=>MZDS3
 fff_shortfan=>魔道祖师 - 墨香铜臭 \| Módào Zǔshī - Mòxiāng Tóngxiù=>MZDS4
 fff_shortfan=>\^Twilight Series\.\*$=>Twilight Series
 fff_shortfan=>\^Twilight \(Movies\.\*$=>Twilight Series
 fff_shortfan=>\^더 게이머 \| The Gamer\.\*\$=>The Gamer
 fff_shortfan=>\^\.\*Solo Leveling\.\*\$=>Solo Leveling
 fff_shortfan=>\^Doctor Who\.\*\$=>Doctor Who
 fff_shortfan=>\^Game of Thrones\.\*\$=>GoT
 fff_shortfan=>\^\.\*Song of Ice and Fire\.\*\$=>GoT
 fff_shortfan=>\^House of the Dragon\.\*\$=>GoT
 fff_shortfan=>\^Chronicles of Narnia\.\*\$=>Chronicles of Narnia
 fff_shortfan=>\^The Vampire Diaries\.\*\$=>The Vampire Diaries
 fff_shortfan=>\^The Originals \(TV\)\$=>The Vampire Diaries
 fff_shortfan=>\^Legacies \(TV 2018\)=>The Vampire Diaries
\## LORD OF THE RINGS
 fff_shortfan=>\^The Lord of the Rings\.\*\$=>LotR
 fff_shortfan=>\^The Hobbit\.\*\$=>The Hobbit



## Link to guide on Generate Cover plugin usage for custom covers

I am not going to even start covering this myself, even though I do use it. But this document is long enough (over 40 pages in Word!).

You can start with wordsandpics’ guide here: [https://wordsandpics.github.io/fff-covers/](https://wordsandpics.github.io/fff-covers/)

## Other links and guides

The FFF wiki: [https://github.com/JimmXinu/FanFicFare/wiki](https://github.com/JimmXinu/FanFicFare/wiki)

MobileRead Forum, FanFicFare plugin thread: [https://www.mobileread.com/forums/showthread.php?t=259221](https://www.mobileread.com/forums/showthread.php?t=259221)

MobileRead Forum, Generate Cover plugin thread: [https://www.mobileread.com/forums/showthread.php?t=124219](https://www.mobileread.com/forums/showthread.php?t=124219)

MobileRead Forum, Metadata Management for Fanfiction thread: [https://www.mobileread.com/forums/showthread.php?t=352403](https://www.mobileread.com/forums/showthread.php?t=352403)

Stormy Crossroads guide: [https://maelstrom.quest/2026/02/24/calibre-fff-guide/](https://maelstrom.quest/2026/02/24/calibre-fff-guide/)
