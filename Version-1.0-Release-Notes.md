This is the first and probably last release unless someone finds some bug. 

Post Installation Instruction:

1. You'll need to import your groups/teams/fixtures - download this file and follow the read me instructions
2. Add staff to the Permissions sets for ReadAccess and add the Admin to FullAccess
3. Test - the trigger on the Euro Match object will only fire if you have a Euro Group set and you confirm that the match has had Result.

Extra Steps:

I integrated it into chatter and so have 2 process builder's up and running that are not including in this package.

Idea - 

1. Create a Chatter Group (Euro 2016) - invite your 24 members to the group
2. Create a Process Builder on the Euro Team object - this process should post to that group when the User__c!=null and RegistrationChatterPostSent__c==false, ensure that it posts to your chatter group as one part, another part should set the RegistrationChatterPostSent__c to true to prevent it posting twice.
3. Create a Process Builder on the Euro Match object - this process will post the result once an admin adds it, again make sure for this process that you set the field Result_Shared__c == true to prevent recursive posting


This release contains:

1. Custom Objects - 

Euro Team - This stores the teams competing in the Euros
Euro Group - This is used to give the teams a bit of structure and to manage the first group stage of the tournament
Euro Match - This stores all the matches for the entire tournament

2. Apex Trigger

EuroTrigger - After Update will call the EuroTrigger class a run a method to perform a rollup of W/D/L/Pts/GF/GA during the Group Stages, this is applied to the Euro Match object.

3. Apex Classes

eurodetails - this is the tracker class that provides a breakdown of each stage of the tournament with fixtures/tables/results
eurofixtures - Comprehensive list of team fixtures/results for the tournament.
euromyteam - If you have a team then it will give you a list of fixture/results for your team.
euroregister - This is the controller for the registration page, it displays a list of available teams, a list of taken teams and a nifty little random selector button.
euroregisterrun - This is an controller class that onload registers the users with their team, has build in error checking to be sure one person can't get 2 teams or that 2 people can't get the same team.
EuroTriggers - This class has one method in it which is used by the EuroTrigger.

4. Visualforce Pages

EuroFixtures - Displays a full list of Fixtures & Results.
EuroMyTeam - Display a list of the Users Fixtures & Results.
EuroRegister - Display a list of teams available and teams taken plus a nice big sexy button that will randomly assign a team to the user if they do not have one already.
EuroSceptic - This is the page that registers the user.
EuroStatus - The main tracker page that displays groups/stages fixtures/results/tables.

5. Permission Sets

Euro2016_Full - this will allow an admin to update match results/teams/groups etc.
Euro2016_Read - this is the permission to give to your users, it will allow them to register and view the tracker.