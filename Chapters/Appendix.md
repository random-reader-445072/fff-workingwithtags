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
<br>
\## keep values in order for the titlepage<br>
keep_in_order_characters:true<br>
keep_in_order_genre:true<br>
keep_in_order_category:true<br>
keep_in_order_fandoms:true<br>
keep_in_order_ships:true<br>
<br>
\## add data sets<br>
add_to_extra_valid_entries:,fff_shortfan,fff_romantic,fff_platonic,fff_mainship<br>
<br>
\## SETUP fff_shortfan<br>
include_in_fff_shortfan:fandoms<br>
keep_in_order_fff_shortfan:true<br>
<br>
\## SETUP fff_romantic and fff_platonic<br>
include_in_fff_romantic:ships<br>
include_in_fff_platonic:ships<br>
keep_in_order_fff_romantic:true<br>
keep_in_order_fff_platonic:true<br>
<br>
\## SETUP fff_mainship<br>
include_in_fff_mainship:ships<br>
keep_in_order_fff_mainship:true<br>
<br>
\## Definine ship dividers<br>
include_metadata_pre:<br>
 fff_romantic=\~\/<br>
 fff_platonic=~\&amp;<br>
 fff_mainship=\~/<br>
 <br>
\## add to replace metadata<br>
add_to_replace_metadata:<br>
 fff_mainship_LIST=>\^\(\.+?)\(?:\, \.\*\)\$=>\\1<br>
<br>
\## replace_metadata<br>
replace_metadata:<br>
\## PUBLISHER<br>
 publisher=>\^archiveofourown.org\$=>AO3 by FFF<br>
\## PERCY JACKSON<br>
 fff_shortfan=>\^Percy Jackson\.\*\$=>Percy Jackson<br>
\## HARRY POTTER<br>
 fff_shortfan=>\^Harry Potter\.\*\$=>Harry Potter<br>
 fff_shortfan=>\^Fantastic Beasts\.\*\$=>Harry Potter<br>
\## MARVEL<br>
 fff_shortfan=>\^Marvel\.\*\$=>MCU<br>
 fff_shortfan=>\^\.\*\(Marvel\.\*\$=>MCU<br>
 fff_romantic,fff_mainship=>\^Loki\/Tony Stark$=>Tony Stark/Loki<br>
\# fff_shortfan=>\^\.\*Marvel[\s\b]\.\*\$=>MCU<br>
 fff_romantic,fff_mainship=>\^Loki\/Tony Stark$=>Tony Stark/Loki<br>
 fff_shortfan=>\^[Cc]aptain [Aa]merica\.\*\$=>MCU<br>
 fff_shortfan=>\^The Avengers\.\*\$=>MCU<br>
 fff_shortfan=>\^Avengers\.\*\$=>MCU<br>
 fff_shortfan=>\^Thor\.\*\$=>MCU<br>
 fff_shortfan=>\^Iron Man\.\*\$=>MCU<br>
 fff_shortfan=>\^Black Panther\.\*\$=>MCU<br>
 fff_shortfan=>\^Shang-Chi\.\*\$=>MCU<br>
 fff_shortfan=>\^Black Widow\.\*\$=>MCU<br>
 fff_shortfan=>\^Doctor Strange\.\*\$=>MCU<br>
 fff_shortfan=>\^Deadpool\.\*\$=>MCU<br>
 fff_shortfan=>\^Hulk\.\*\$=>MCU<br>
 fff_shortfan=>\^Ant-Man\.\*\$=>MCU<br>
 fff_shortfan=>\^Spider\.\*\$=>MCU<br>
 fff_shortfan=>\^Invaders \(Marvel\)$=>MCU<br>
 fff_shortfan=>\^Loki\.\*\$=>MCU<br>
 fff_shortfan=>\^Thunderbolts\.\*\$=>MCU<br>
 fff_shortfan=>\^WandaVision\.\*\$=>MCU<br>
 fff_shortfan=>\^Hawk[Ee]ye\.\*\$=>MCU<br>
 fff_shortfan=>\^The Falcon and the Winter Soldier\.\*\$=>MCU<br>
 fff_shortfan=>\^Captain Marvel\.\*\$=>MCU<br>
 fff_shortfan=>\^Guardians of the Galaxy\.\*\$=>MCU<br>
 fff_shortfan=>\^Agent Carter\.\*\$=>MCU<br>
 fff_shortfan=>\^Agents of S\.\*\$=>MCU<br>
 fff_shortfan=>\^The Incredible Hulk\.\*\$=>MCU<br>
 fff_shortfan=>\^The Incredible Marvel\.\*\$=>MCU<br>
 fff_shortfan=>\^The Defenders\.\*\$=>MCU<br>
 fff_shortfan=>\^Daredevil\.\*\$=>MCU<br>
 fff_shortfan=>\^Marvel Avengers Movies Universe$=>MCU<br>
 fff_shortfan=>\^marvel movies\.\*\$=>MCU<br>
 fff_shortfan=>\^the avengers 2012$=>MCU<br>
 fff_shortfan=>\^Tasertricks\.\*\$=>MCU<br>
 fff_shortfan=>\^Wintershock\.\*\$=>MCU<br>
 fff_shortfan=>\^Winter Soldier\.\*\$=>MCU<br>
 fff_shortfan=>\^MCU$=>MCU<br>
 fff_shortfan=>\^Romanogers\.\*\$=>MCU<br>
 fff_shortfan=>\^the winter soldier\.\*\$=>MCU<br>
 fff_shortfan=>\^What If\.\*\$=>MCU<br>
 fff_shortfan=>\^wintershieldshock\.\*\$=>MCU<br>
 fff_romantic,fff_mainship=>Phil Coulson\/Darcy Lewis=>Darcy Lewis/Phil Coulson<br>
\## STAR WARS<br>
 fff_shortfan=>\^[Ss]tar [Ww]ars\.\*\$=>Star Wars<br>
 fff_shortfan=>\^The Force Awakens\.\*\$=>Star Wars<br>
 fff_shortfan=>\^The Last Jedi$=>Star Wars<br>
 fff_shortfan=>\^Reylo\.\*=>Star Wars<br>
 fff_shortfan=>\^\#Reylo\.\*=>Star Wars<br>
 fff_romantic,fff_mainship=>Rey\/Ben\.\*=>Rey/Kylo Ren|Ben Solo<br>
 fff_romantic,fff_mainship=>Kylo Ren\/Rey=>Rey/Kylo Ren|Ben Solo<br>
\## THE HUNGER GAMES<br>
 fff_shortfan=>\^\.\*Hunger Games\.\*\$=>The Hunger Games<br>
 fff_shortfan=>\^The Ballad of Songbirds\.\*\$=>The Hunger Games<br>
 fff_shortfan=>\^\.\*Sunrise [Oo]n [Tt]he Reaping\.\*\$=>The Hunger Games<br>
\## STAR TREK<br>
 fff_shortfan=>\^Star Trek 2009$=>Star Trek (Kelvin)<br>
 fff_shortfan=>\^Star Trek: Alternate Original\.\*\$=>Star Trek (Kelvin)<br>
 fff_shortfan=>\^Star Trek AOS$=>Star Trek (Kelvin)<br>
 fff_shortfan=>\^Star Trek Reboot$=>Star Trek (Kelvin)<br>
\## JANE AUSTEN<br>
 fff_shortfan=>\^Sanditon\.\*\$=>Austen: Sanditon<br>
 fff_shortfan=>\^AUSTEN Jane\.\*\$=>Austen:<br>
 fff_shortfan=>\^Emma - Jane Austen$=>Austen: Emma<br>
 fff_shortfan=>\^Emma \(2020\)$=>Austen: Emma<br>
 fff_shortfan=>\^Emma \(TV 2009\)$=>Austen: Emma<br>
 fff_shortfan=>\^Sense and Sensibility\.\*\$=>Austen: Sense and Sensibility<br>
\## DCU<br>
 fff_shortfan=>\^Batman\.\*\$=>DCU<br>
 fff_shortfan=>\^DCU Anim\.\*\$=>DCU<br>
 fff_shortfan=>\^Justice League\.\*\$=>DCU<br>
 fff_shortfan=>\^DC Extended\.\*\$=>DCU<br>
 fff_shortfan=>\^Arrow \(TV\.\*\$=>DCU<br>
 fff_shortfan=>\^Batwoman\.\*\$=>DCU<br>
 fff_shortfan=>\^Harley Quinn\.\*\$=>DCU<br>
 fff_shortfan=>\^Supergirl\.\*\$=>DCU<br>
 fff_shortfan=>\^The Flash \(TV\.\*\$=>DCU<br>
 fff_shortfan=>\^Wonder Woman\.\*\$=>DCU<br>
 fff_shortfan=>\^DC's Legends\.\*\$=>DCU<br>
 fff_shortfan=>\^Titans \(TV\.\*\$=>DCU<br>
 fff_shortfan=>\^Superman\.\*\$=>DCU<br>
 fff_shortfan=>\^DC Animated\.\*\$=>DCU<br>
 fff_shortfan=>\^World's Finest\.\*\$=>DCU<br>
 fff_shortfan=>\^DCU \(Comics\)$=>DCU<br>
\## OTHER FANDOMS<br>
 fff_shortfan=>\^Bridgerton\(\.\*)=>Bridgerton Series<br>
 fff_shortfan=>\^Biohazard\(\.\*)=>Resident Evil<br>
 fff_shortfan=>\^Resident Evil\(\.\*)=>Resident Evil<br>
 fff_shortfan=>\^Alpha and Omega - Patricia Briggs=>Alpha and Omega (Patricia Briggs)<br>
 fff_shortfan=>\^Mercy Thompson Series\.\*=>Mercy Thompson (Patricia Briggs)<br>
 fff_shortfan=>\^Stephanie Plum\.\*=>Stephanie Plum (Janet Evanovich)<br>
 fff_shortfan=>\^Buffy the Vampire\.\*\$=>Buffy the Vampire Slayer<br>
 fff_shortfan=>\^North and South - Elizabeth Gaskell\.\*\$=>Gaskell: North & South<br>
 fff_shortfan=>\^Pirates of the Carib\.\*\$=>Pirates of the Caribbean<br>
 fff_shortfan=>\^The Last of Us\.\*\$=>The Last of Us<br>
 fff_romantic,fff_mainship=>Richard Carlisle\/Mary Crawley=>Mary Crawley/Richard Carlisle<br>
 fff_romantic,fff_mainship=>Simon Basset\/Daphne Bridgerton=>Daphne Bridgerton/Simon Basset<br>
 fff_romantic,fff_mainship=>\^Kate Beckett\/Richard Castle$=>Caskett<br>
 fff_shortfan=>\^Doctor Who\.\*\$=>Doctor Who<br>
 fff_shortfan=>\^Game of Thrones\.\*\$=>GoT<br>
 fff_shortfan=>\^\.\*Song of Ice and Fire\.\*\$=>GoT<br>
 fff_shortfan=>\^House of the Dragon\.\*\$=>GoT<br>
 fff_shortfan=>\^Chronicles of Narnia\.\*\$=>Chronicles of Narnia<br>
 fff_shortfan=>\^The Vampire Diaries\.\*\$=>The Vampire Diaries<br>
 fff_shortfan=>\^The Originals \(TV\)$=>The Vampire Diaries<br>
 fff_shortfan=>\^Legacies \(TV 2018\)=>The Vampire Diaries<br>
\## LORD OF THE RINGS<br>
 fff_shortfan=>\^The Lord of the Rings\.\*\$=>LotR<br>
 fff_shortfan=>\^The Hobbit\.\*\$=>The Hobbit<br>
\## TEST FOR OTHERS<br>
 fff_shortfan=>\^Avatar\: The Last Airbender$=>ATLA<br>
 fff_shortfan=>\^\.\*Hero Academia\.\*\$=>My Hero Academia<br>
\# fff_shortfan=>陈情令 \| The Untamed\(\.\*)=>MZDS3<br>
\# fff_shortfan=>魔道祖师 - 墨香铜臭 \| Módào Zǔshī - Mòxiāng Tóngxiù=>MZDS4<br>
 fff_shortfan=>\^Twilight Series\.\*\$=>Twilight Series<br>
 fff_shortfan=>\^Twilight \(Movies\.\*\$=>Twilight Series<br>
 fff_shortfan=>\^더 게이머 \| The Gamer\.\*\$=>The Gamer<br>
 fff_shortfan=>\^\.\*Solo Leveling\.\*\$=>Solo Leveling<br>
\## ----------- GENERAL STUFF<br>
 characters=>\^OC(s|)$=>Original Character(s)<br>
 characters=>\^OFC(s|)$=>Original Female Character(s)<br>
 characters=>\^OMC(s|)$=>Original Male Character(s)<br>
 characters=>\^Original \(\.\*)Character(\(s\)|s|)\.\*\$=>Original Character(s)<br>
\# category=> (- All Media Types|- Fandom|\(Movies\)|\(Movie [0-9]+\)|\(Comics\)|\(TV\))$=><br>
 characters=>\(mentions of\) =><br>
 characters=> \([Ch]haracter\)=><br>
 characters=> ?\((cameo|briefly|if you squint|sort of)\)=><br>
 characters=> - Character=><br>
 characters=>\^Other mentions$=><br>
\## replace orphan_account author links with one that works.<br>
 authorUrl=>(/users/orphan_account)/pseuds/\.\*\$=>\1<br>
<br>
<br>
## More replace_metadata: samples<br>
<br>
I am not going to “discuss” these, but just listing some of these other examples. Some of these are already in my personal.ini as above but were not discussed in the sections on changing fandom names, etc. Some of these I have not tested extensively; they were quickly done for other users to try. Remember…you can change them to your own preferences.<br>
<br>
 publisher=>\^archiveofourown.org$=>AO3 by FFF<br>
 fff_shortfan=>\^Avatar\: The Last Airbender$=>ATLA<br>
 fff_shortfan=>\^\.\*Hero Academia\.\*\$=>My Hero Academia<br>
 fff_shortfan=>陈情令 \| The Untamed(\.\*)=>MZDS3<br>
 fff_shortfan=>魔道祖师 - 墨香铜臭 \| Módào Zǔshī - Mòxiāng Tóngxiù=>MZDS4<br>
 fff_shortfan=>\^Twilight Series\.\*$=>Twilight Series<br>
 fff_shortfan=>\^Twilight \(Movies\.\*$=>Twilight Series<br>
 fff_shortfan=>\^더 게이머 \| The Gamer\.\*\$=>The Gamer<br>
 fff_shortfan=>\^\.\*Solo Leveling\.\*\$=>Solo Leveling<br>
 fff_shortfan=>\^Doctor Who\.\*\$=>Doctor Who<br>
 fff_shortfan=>\^Game of Thrones\.\*\$=>GoT<br>
 fff_shortfan=>\^\.\*Song of Ice and Fire\.\*\$=>GoT<br>
 fff_shortfan=>\^House of the Dragon\.\*\$=>GoT<br>
 fff_shortfan=>\^Chronicles of Narnia\.\*\$=>Chronicles of Narnia<br>
 fff_shortfan=>\^The Vampire Diaries\.\*\$=>The Vampire Diaries<br>
 fff_shortfan=>\^The Originals \(TV\)\$=>The Vampire Diaries<br>
 fff_shortfan=>\^Legacies \(TV 2018\)=>The Vampire Diaries<br>
\## LORD OF THE RINGS<br>
 fff_shortfan=>\^The Lord of the Rings\.\*\$=>LotR<br>
 fff_shortfan=>\^The Hobbit\.\*\$=>The Hobbit<br>

<br><br><br>

## Link to guide on Generate Cover plugin usage for custom covers

I am not going to even start covering this myself, even though I do use it. But this document is long enough (over 40 pages in Word!).

You can start with wordsandpics’ guide here: [https://wordsandpics.github.io/fff-covers/](https://wordsandpics.github.io/fff-covers/)
<br><br><br>

## Other links and guides

The FFF wiki: [https://github.com/JimmXinu/FanFicFare/wiki](https://github.com/JimmXinu/FanFicFare/wiki)

MobileRead Forum, FanFicFare plugin thread: [https://www.mobileread.com/forums/showthread.php?t=259221](https://www.mobileread.com/forums/showthread.php?t=259221)

MobileRead Forum, Generate Cover plugin thread: [https://www.mobileread.com/forums/showthread.php?t=124219](https://www.mobileread.com/forums/showthread.php?t=124219)

MobileRead Forum, Metadata Management for Fanfiction thread: [https://www.mobileread.com/forums/showthread.php?t=352403](https://www.mobileread.com/forums/showthread.php?t=352403)

Stormy Crossroads guide: [https://maelstrom.quest/2026/02/24/calibre-fff-guide/](https://maelstrom.quest/2026/02/24/calibre-fff-guide/)
