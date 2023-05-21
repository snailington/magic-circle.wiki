Here's a quick guide for using Magic Circle to link characters on D&D Beyond with your Owlbear Rodeo room:
1. First install the Magic Circle extension itself (https://magic-circle.owlbear.snail.moe/manifest.json)
2. Choose which source you want to use, currently you have two options here: 
    - If all the DDB characters are in the same campaign then just one player in the room can run ob-remote to collect rolls for the entire campaign. [Read the "Using ob-remote" section if you go this route.](#using-ob-remote)
    - Otherwise, each player can install a browser extension and link their characters individually. [Read the "Using Beyond20" section for more.](#using-beyond20)
3. Where do you want to send the rolls? If you're using [Sending Stones](https://github.com/snailington/sending-stones) or another Magic Circle compatible message log, you're done. If you're using Rumble! then click the gear in the bottom left of Magic Circle and enable the "Route to Rumble" option. If your players are using Beyond20, then they will also need to do this.

## Using ob-remote
1. Download (ob-remote)[https://github.com/snailington/ob-remote].
2. Open the "ddb-example.json" file in a text editor. You will need to find your D&D Beyond user ID, auth token, and campaign game ID to fill in the fields in this file.
2. Open up https://dndbeyond.com in a web browser.
3. Open up your web browser's inspector and type Cobalt.User.ID to get your user ID, copy this into the userID field in the JSON.
4. Go to the inspector's storage tab, and locate dndbeyond.com's cookies.
5. Copy the value of the CobaltSession cookie into the token field of the JSON.
6. Go to your campaign's page, the number at the end of the URL is your game ID. Copy that into the gameID field of the JSON.
7. Save the JSON file to the same directory as ob-remote as "ddb.json"
8. Open a command prompt and run ```ob-remote ddb```. Copy the import string it generates.
9. In Owlbear Rodeo, open the Magic Circle extension and click the "New Source" button in the bottom left, click "Import a Source" and paste the import string that you copied in the last step. Click import.

Once setup is complete you should not need to do these steps again. Just run ```ob-remote ddb``` to bring the DDB tunnel back up. Only one player needs to do this procedure to collect rolls for the entire DDB campaign.

## Using Beyond20
1. Install the fork of Beyond20 that includes Owlbear Rodeo support: <https://github.com/gludington/Beyond20> (normal Beyond20 will not work, as it does not support Owlbear)
2. In Owlbear Rodeo, open the Magic Circle extension and click the "New Source" button in the bottom left, then click "Manual Setup".
3. In the setup menu, click the "Source Type" dropdown and select "OB-Beyond20". Click import.

Each player that wants to collect their rolls via Beyond20 will need to do this.