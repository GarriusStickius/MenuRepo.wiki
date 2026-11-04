UPLOAD 1: To start the menu I have made the basic feature of switching between the holding menu and the Main menu using a simple "AnyKey" script that would then change scene. I was initially going to use the player input system as I could not find a way to get this done but after even more research it was only a small line of code rather then these large strings people proposed on various sites. This encouraged me to ask around and work with those also on this project for answers and ideas as well as research so we could all come to simpler and cleaner code.

<img width="517" height="375" alt="image" src="https://github.com/user-attachments/assets/e5e7c589-fa5b-4b48-bd3c-1dce3bb613b8" />

UPLOAD 2: Next was to add new scenes for the other menus, so I added a new scene for each menu, added a canvas and applied the corresponding prefab as well as an extra "yes or no" menu for quitting the game as quite a few games have these and it would avoid accidental shut downs or the player closing before saving in a real game. I Applied functions to the menu buttons allowing Players to reach the settings menu as well as return to the press to start menu with the quit button. Me and a peer were both having an issue with the buttons not being clicked, then noticed they didn't have any reaction (visually going darker) to the mouse at all. We discovered the fix after searching through our main suspicion, that it was something wrong with the logo and possibly background image. We were correct to assume this and solved the issue by disabling the logo image and background image's graphic raycasters. Once this was complete I Uploaded and moved onto the function scripts.

Upload 3
This was a fairly rinse and repeat sequence filled mostly by testing. The image below shows the base skeleton code I would change to fit the pages, by altering the name and scene number to corelate as they were in the scene building menu. On later review I realised I should have just made one large script mixing all of them with each function to their scenes as well as the quit application button and both "Yes" "No" variations and will be sure to keep this in mind for future projects.
<img width="350" height="197" alt="Code3" src="https://github.com/user-attachments/assets/7b83a34a-1ae5-406d-85ce-2bdd3555cd9a" />

<img width="373" height="307" alt="Code2" src="https://github.com/user-attachments/assets/910d4366-be38-4e7c-be42-15914768fe98" /> 



UPLOAD 3: Once all the menu buttons were linked up I focused on making the graphics settings ready to be plugged into a real games graphics. Me and a peer went through how to save a json, this was far out of my expertise so I spent more time focusing on learning as we went, admittedly I will need to study the code further to deepen my understanding. The image bellow shows the start of the code making and logging the Json file's location and allocating it for rewriting to save preferences as variables and their values. the next half is the main code that does the rewriting to edit the preference to the desired value.
<img width="518" height="1021" alt="code 4" src="https://github.com/user-attachments/assets/c015095b-a297-43b4-858f-3793eb78dfce" />
<img width="586" height="1042" alt="Code 5" src="https://github.com/user-attachments/assets/726a2689-900b-44bd-9fc0-af3254a5e57b" />

The extras I would have added would have been a change to this code to make it only save after a save button has been hit by the player and to use the overall quality to overwrite the values of each setting and also added another called "Custom" which would be activated when the player changed from a preset set to match their desires of quality and customise their own experience.
