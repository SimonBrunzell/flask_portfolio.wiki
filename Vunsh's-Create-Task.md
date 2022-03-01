## Plan
StudyBot - Learning brought to Discord.

Setup Discord Application Instance.

Setup Github Repository.

Create handler to make commands and handle events in an organized manner.

Create command interface in StudyBot.

Setup MongoDB database for communication between bot and website.

Include ability to alter database on the website.

## Purpose
The purpose of Studybot is to bring learning to students on Discord, an extremely popular social media platform. Discord has an extensive API and developer tools that allow for bots and applications to be made that can directly interact with Discord and its users. Studybot has many features that enhance the learning experience of users while they browse Discord. You are able to schedule reminders and view them right on the application, and get notifications when your reminders occur. In addition, you are able to play music by either searching for a song through Discord or supplying a YouTube video link. This allows users to collaborate with peers in voice channels while also listening to music with them. Studybot also has the capability to play audio tracks such as podcasts or study guides, adding another way to study while on Discord. It is an extremely user friendly bot that is a fun addition to any Discord server.

In the video (attatched in the video section) of Studybot in use, its invite link on the PBL website is displayed. Upon clicking the invite button, you are sent directly to Discord's invite api and through there you can invite the bot. The video showcases Studybot's music functionality and the reminders. It quickly goes over how a database is used for reminders as well. To make the bot peform tasks, users send a message in a channel with the bot prefix, which is "s!". They can then use different commands to interact with the bot, and the bot responds. For example, s!play relaxing music will make Studybot search up "relaxing music" on youtube and play the first result in a voice channel.

## Code Examples
Lists are frequently used in Studybot, and are vital to its performance. Below is an example list taken straight from an SQL database entry for a reminder.
![image](https://user-images.githubusercontent.com/77084624/156261494-f739ce3e-43e3-4582-8b78-61b3300af49d.png)
As shown, this list has keys that represent different data that is important to this specific reminder. This data is used when a user views active reminders using s!reminders. Time represents how many minutes the reminder was scheduled for, current represents the date timestamp object of when the reminder was created, and reminder represents the actual task the user supplied to be reminded for. After a user's reminder is done, Studybot deletes the entries in the database for that reminder, leaving an empty list.

Another example of a list being used is through the music functionality of Studybot. 
![image](https://user-images.githubusercontent.com/77084624/156262087-8493b696-4fd9-4131-be7e-4bb70bc3020a.png)
This code shows how the list "queries" is altered depending on inputs from the user. Queries represents the song query that will be played by the bot. When a user tries to play another song while an active song is already playing, the requested song is pushed to the list "queries". After the current song is over, the bot will automatically move to the next item in the list "queries" and play that song. This process can be done an infinite amount of times until the user leaves the channel or stops the music. The query system is vital to music as it allows for users to request songs to play beforehand rather than at that present moment. If the list is empty, the music() function is called which plays the song the user provided.

Procedures, or functions are an important part of the music functionality in Studybot
![image](https://user-images.githubusercontent.com/77084624/156262613-7226f7ef-ad41-4c69-8ff2-84a1014b0810.png)

