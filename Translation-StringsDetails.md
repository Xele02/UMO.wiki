This page will be updated with detailed information of some type of strings in the game.

# Adventure texts

Adventure is the dialog mode in the game, where the character are talking with 2d background.

![image](https://github.com/user-attachments/assets/3af75d57-1bf1-47cc-b4a8-6c2e55b49be2)

The name of the character come from the **snsdb_text** list, with the keys (Context) starting with **chara_name_** : [weblate link](https://umo-translate.xele.org/browse/umo/database/snsdb_text/ja/?q=chara_name_&sort_by=-priority%2Cposition&checksum=)

The content of the dialog is in the **adv_text** list : [weblate link](https://umo-translate.xele.org/projects/umo/database/adv_text/) . The format of the string key (Context) is : adv_XXXXXX_YYYY_msg. **XXXXXX** is the dialog id, each text with the same dialog id are in the same dialog. **YYYY** is the sentence id. They are played in order.

To know which character is saying a sentence, you can check in the **explanation** box the name when it has been set.
![image](https://github.com/user-attachments/assets/c1dec467-63f6-4540-b962-8af33bd22df5)

If not, you can find [here](https://github.com/Xele02/UMO-translation/blob/weblate/adv_speaker_list.txt) a list of the speaker for each id.

## Size limit

When you save a translation, you can see how it should display in the box ingame in the **Things to check** => **Maximum size of translation** box on the right.

You can use 3 lines. Do not use the auto wrap, but add manually line return. Since the game display text character by character, is you use word wrap, the last word on the line will start to display, then move to the next line when there is no place left, which is not the wanted effect :

If you enter for example in one line : "tmp tmp tmp tmp tmp tmp tmp tmp tmp tmp this is a lonnnng", before the display of the g, the game will display : 

![image](https://github.com/user-attachments/assets/317f77ea-d27e-4c3a-aae1-5fb860f3d0f9)

After displaying the g, the word wrap put the word in the next line : 

![image](https://github.com/user-attachments/assets/89d93293-d175-4f94-a9b5-a79e31d118c3)

So enter for translation : 

    tmp tmp tmp tmp tmp tmp tmp tmp tmp tmp this is a 
    lonnnng

Which will start the word "lonnnng" directly in the next line when the game start to write the l letter.

# Tutorials dialogs

Tutorials dialogs are the texts displayed like the adventure dialogs, but for tutorial texts : 

![image](https://github.com/user-attachments/assets/7443f7c7-12d0-4022-ba4d-85af8ce7a2c4)

The characters name use the same **snsdb_text** list than the adventure dialog. The texts are in the **tutominiadvdb_text** list : [weblate link](https://umo-translate.xele.org/projects/umo/database/tutominiadvdb_text/) . The format of the key/context is tuto_miniadv_XXXX_YYYY_msg and works like the adventure context. You can also use up to 3 lines and the size rules are the same than the adventure ones.

# Tutorials panels

The tutorials panels are the widget displayed like that : 

![image](https://github.com/user-attachments/assets/b2f2e1fe-0f64-4885-9a71-cc6a1115d0cc)

Both titles and messages are found in the **[tutoPictDb_text](https://umo-translate.xele.org/projects/umo/database/tutopictdb_text/)** list.

Each popup is made from a title and a message. The title use the format tutopict_XXXX_YYYY_title and the message the format tutopict_XXXX_YYYY_msg. All tutorials in the same XXXX group are displayed with the next button. Each YYYY sort the tutorials. If a title text is empty, the previous one is used.

The titles and messages have the max size check setup. Titles need to be on one line. Messages use the same rules than the tutorials dialogs.

# Plate skills

Plate skills are displayed in multiple UI : 

![image](https://github.com/user-attachments/assets/a9f71371-49e6-4a61-8b9f-2a429fe88ae7)
![image](https://github.com/user-attachments/assets/eb847650-59d5-4416-a644-c58f2c448315)
![image](https://github.com/user-attachments/assets/ad4c6515-cd40-4dd7-ad8a-c1ba0d1df4f5)
![image](https://github.com/user-attachments/assets/1cf6bb9b-2981-491d-a555-624df01188b3)

The game has 3 types of plate skills, active, live & center skills. Skills names and descriptions are in the list **master**.

* Active skills : name prefix : [a_nm_](https://umo-translate.xele.org/translate/umo/database/master/ja/?q=a_nm_&sort_by=-priority%2Cposition&checksum=), description prefix : [a_dsc_](https://umo-translate.xele.org/translate/umo/database/master/ja/?q=a_dsc_&sort_by=-priority%2Cposition&checksum=)
* Live skills : name prefix : [l_nm_](https://umo-translate.xele.org/translate/umo/database/master/ja/?q=l_nm_&sort_by=-priority%2Cposition&checksum=), description prefix : [l_dsc_](https://umo-translate.xele.org/translate/umo/database/master/ja/?q=l_dsc_&sort_by=-priority%2Cposition&checksum=)
* Center skills : name prefix : [c_nm_](https://umo-translate.xele.org/translate/umo/database/master/ja/?q=c_nm_&sort_by=-priority%2Cposition&checksum=), description prefix : [c_dsc_](https://umo-translate.xele.org/translate/umo/database/master/ja/?q=c_dsc_&sort_by=-priority%2Cposition&checksum=)

A lot of skills use the same translation. You can copy them in weblate easily : change the tabs to **Other occurrences**, then if other same string exist, they will be under the **These strings have differing context, but the same source.**. You can then select one if it's translated, and click on **Apply selected translation to current string** to copy it.

![image](https://github.com/user-attachments/assets/8b8cf635-1977-4e85-bf8a-4d32db0dbf8a)
![image](https://github.com/user-attachments/assets/babe140a-9aa5-4b93-b15a-f9fff25bb9e6)

You can find a list of unique skills texts [here](https://github.com/Xele02/UMO-translation/blob/weblate/skills.txt).

You can test the translation using [this profile](https://github.com/Xele02/UMO-translation/blob/weblate/TestAccounts/CardsSkillsTest/data.json) which have a limited set of cards using all available skills.

## Sizes limit

Skills name have a limit tested in weblate. Center skill have a lower limit because of the display in the popup displaying the 2 center skills. Skills description don't really have a limit, when it's too big, the display is cut and the full text is displayed in a specific popup.
