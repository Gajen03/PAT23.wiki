# IT PAT 2023
## Specification Document
## RHB KICK OFF

***

## **1. Problem summary**

                                      ![](https://github.com/Gajen03/PAT23/blob/master/PAT23/images/rhb.png)

The purpose of RHB KICK OFF is to display all football match scores, football players,team sheets and stats for the students of Reddam House Ballito that take part in the sport. This app will allow any member of the Reddam House community to use it.

 This application will allow the user to input their own match statistics into the application such as, goals scored, who scored them and who was the victor. The user will also be allowed to manage players because with the school frequently changing their will be more students coming to our school and with that add other schools as opponents to face.This application will also allow users to view and manage the team sheets of the Reddam House football teams.You can also make your own teams and transfer players in and out of others. 

This application's target user group will be all students,teachers and coaches of Reddam House Ballito who have an interest or want to know more about RHB FC. Sometimes people can't come to football matches and still want to know what happened during them. This app is the perfect solution for that problem as not only does it give you match results it also gives you the stats along with it.The application will focus on teams at Reddam House Ballito.


***

## **2. Motivation and Research**

### 2.1. Existing solution

There are many applications similar to my application that i have used as inspiration, examples:

- [Premier League - Official App](https://www.premierleague.com/)
- [Live Soccer TV](https://www.livesoccertv.com/)
- [Sky Sports Football Center](https://www.skysports.com/mobile/apps/9653613/football-score-centre)
-[The Sports](https://www.thesports.com/)

*Reference links added to text*

The [Premier League - Official App](https://www.premierleague.com/) has the function of viewing upcoming fixtures, match results,team sheets and players and their own stats. These are some of the many features that the app has but these were highlighted as they are similar functions which will be included in my application. I took inspiration from the player stats the Premier League app provides in that i will be including player goals,assists,cards and clean sheets in my app. When viewing results in the Premier League App you can see the date,location,teams that players score and a timeline of the match showing when a highlight occurs.

References:

www.thesports.com. (n.d.). TheSports - Football API, Best Sports API for Developers. [online] Available at: https://www.thesports.com//
Premierleague.com. (2019). Premier League Football News, Fixtures, Scores & Results. [online] Available at: https://www.premierleague.com/.
www.livesoccertv.com. (n.d.). Live Soccer TV - Online Streaming and TV Listings, Live Football Scores, Fixtures, Tables, Results, News, Pubs and Video Highlights. [online] Available at: https://www.livesoccertv.com/.
‌SkySports. (2018). Football (Sky Sports). [online] Available at: https://www.skysports.com/football.



### 2.2. How my project will differ from the current available programs


This app is similar to the Premier League-Official App and FIFA.
You can create teams and players, add match results and manage teams.

Every squad member of the team is added to the  teams team sheet of a team the user can create in the app, however schools are ever changing therefore I created the option to add/delete players to the team .

This app will also have a player rating system for the players in squads. Each player will start off with a base rating and depending on how they play during fixture their rating will either increase or decrease depending on their own personal stats


***

## **3. Specifications of program functionality**
///// PENDING A LOT

### 3.1. Login Screen 
User must be able to login using a username and password
User must be able to sign up by create a username and password

### 3.2. Home Screen
User will be given a short description of what the app is about which they can view
The user can view the top goal scorers for boys and girls
The user can view the latest fixture played by both the girls and boys teams on a frame

### 3.3. Teams
The user must be able to view the teams and players in them
Including details: Name,Surname,Age,Position and Gender that the user can view
Team Manager(Add/delete players from teams)
The user must be able to create new Team
Team Name
School
Coach
	
### 3.4. Stats 
The user must be able to view the stats for a selected team:
Team Coach
Team Goals
Wins
Draws
Losses
Top Goal Scorer
Top Assister

### 3.5. Players
The user must be able to Add/Delete Players including the following
Name
Surname
Age
Position
Gender
Ecah player will have a stat screen that is calculated that includes
Goals
Assists,
red and yellow cards
Position


### 3.6. Match Results Screen
The user must be able to view all the results from games played regarding the team selected
Including:
The names of both teams that played
Goals scored by both teams
Location of the match
Who scored the goals
Who Assisted the goals
Who got carded

### 3.7. Add Match Results Screen
The user must be able to add a new match results which includes:
The names of both teams that played
Goals scored by both teams
Location of the match
Date of the match
Opponent Goals
Who scored the goals
Who Assisted the goals
Who got carded


***

## **4. Specifications of interface**
///// PENDING
### 4.1. Theme
![](https://github.com/Gajen03/PAT23/blob/master/PAT23/images/hex.png)
*hex codes are below colours*

Colour Names:
Black
Yellow
Gold
Cobalt Blue
Navy blue


### 4.2. Font 


CALIBRI   ⬇️

Title
Title
Title
Title
Title





### 4.3. UI Component
/// PENDING A LOT

### JTable
Team Sheets(Used in cases where user is viewing the players in a team as it
provides a practical way for the user to view all players in said team)

### JList
Players (Used In cases where the users is able to move a player from one   team to another and when selecting a player to view their stats or deleting the player)

### JComboBox
Teams(Used in cases where user selects a team they would like to view)
Location(Used in the case of add a match result when the user wants to state the location of the match)
Position(Used in the case of adding a new player when selecting the position of said player )


***

##** 5. Specifications of help**


There will be pop up Help Screens throughout the App which will include what the user did incorrectly and what they must do to correct it.

Example: When the user is inputting a new player's name but they type an integer the pop up will appear telling the user their input is incorrect.

// insert screenshot of popup menu here

There will be a brief help screen that will explain how to use the Application. This will include step-by-step instructions for inputs, explains the purpose of certain functions within the app and will include a few screenshots for what to expect to happen if you have done everything correctly.

// insert screenshot of the help screen

The application will include in app instructions where user input is necessary. This will help the user see the requirements of the input and follow them.

Example: When the user is inputting a new player's name but they type an integer there will be text on screen telling the user to input a letter not an integer.

// insert screenshot of the instructions on screen


***

## **6. Specifications of permanent data storage**
//// PENDING 

### 6.1 Users
Username
Password

### 6.2 Create Login
New Username
New Password

### 6.3 Players
Name
Surname
Age
Position
Kit Number


### 6.4 Team
Name
School
Coach

### 6.5 Game
Teams that Played
Team opponents score
Location
Date
Players who scored
Players who assisted
Players who carded
Per Player
Goals
Assists
Red/Yellow Cards

***

## **7. Hardware and software requirements**

### 7.1 Programmer Requirements

## 7.1.1 Software
Windows 11 Professional (and later versions) Operating System
Java 15 or later versions
Netbeans 12.5 or later versions
Google Docs ∴ An internet connection is required
MySQL Workbench 8.0 CE
Java MySQL Connector (get the proper name)
7.1.2 Hardware
Processor: Intel ® CoreTM i7 – 3520M CPU @ 2.90GHz
RAM: 8.00 GB
Hard disk Space: Minimum 2 GB

## 7.2 User Requirements
### 7.2.1 Software
Windows 7 Professional (and later versions) Operating System
Java 15 or later versions
Netbeans 12.5 or later versions
### 7.2.2 Hardware
Processor: 1.90GHz or faster
RAM: minimum 4.00 GB
Hard disk Space: Minimum 50 MB


