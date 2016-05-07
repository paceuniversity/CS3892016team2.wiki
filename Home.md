# **Meu Pipa**
***
Meu Pipa is an app that allows the user to quickly and easily find kite championships and then join them. They can do this by location to see where people are currently playing or planning on playing. They also will be able to find information on how to build their own kites.

## _**Meet the Team**_
![Team 2 Members](http://i.imgur.com/0mWoL4Y.jpg?1)

| Names | Role | Email |
|:-----:|:-----:|:----:|
| [Christian O'Brien](https://github.com/christianobrien) | Scrum Master | christian.obrien@hotmail.com |
| [Michael Rodriguez](https://github.com/msr23) | Developer | mr33701n@pace.edu |
| [Ryan Faranda](https://github.com/Ryan-Faranda) | Developer | ryan.faranda3@gmail.com |
| [Vinicius Covre](https://github.com/vinacovre) | Product Owner| viniassis@me.com |

## _**Idea Proposal**_
* [Idea Proposal](https://github.com/paceuniversity/CS3892016team2/wiki/Ideal-Proposal)

## _**Calendar**_
* [Calendar](https://calendar.google.com/calendar/embed?src=9u0drlavga9hcdbi91q3opo59k%40group.calendar.google.com&ctz=America/New_York)

## _**Product Backlog**_
* [Issues](https://github.com/paceuniversity/CS3892016team2/issues)
* [Google Docs Spreadsheet](https://docs.google.com/spreadsheets/d/1Arsn7rbqw94aZz50tv5LqOdCNWV-R8CJk4BVjpL6Bl8/edit?pref=2&pli=1#gid=1528932950)
* [Product Backlog Validation sketch](http://i.imgur.com/FPhogun.jpg)
* [VORD requirement elicitation](http://bit.ly/1UNzZB5)
* [Roman's Persona](http://i.imgur.com/sV2MSpX.jpg)
* [Scenarios](https://github.com/paceuniversity/CS3892016team2/wiki/Scenarios)

## _**Architecture & Design**_
* [Architecture](http://imgur.com/PVb8CNg)
* Firebase Database: This is a cloud base database that allows for the serialization and deserialization of java objects in an easy matter. 
* Create Championship Activity: Contains all the input information from the user, this information is also passed to the Championship object, so that the object can be passed directly to the Firebase database.
* Championship Object: Contains the following values: Id, Name, Creator(which is manual since no user profile is being built), Location, Time, Date, Type of Championship, List of Players that belong to the championship in the form of an array list of type Player. Contains getter and setter methods, and a toString method.
* Player Object: Contains the following values: Id, Name, Player Skill. Contains getter and setter methods and a toString method
* View Championship Activity: Pulls the data from the Database and displays the data in the view Championship activity in an organizable view
* Search Championships Activity: Default shows all Championship names in a list view, where the names are click able and pushes to the View Championship Activity. You can also do specific searches to each data type of the Championship class. 
* Groups are to be implemented in the same way, and will be updated when the groups are implemented. 

### **Sketches**
* [v. 1.0] : [image](http://i.imgur.com/zbytCuS.jpg)
* [v. 1.1] : [image 1](http://i.imgur.com/lYyigGk.jpg) & [image 2](http://i.imgur.com/Kbntkxy.jpg)


### **Prototype**
* [v. 1.0] : [Album](http://imgur.com/a/8eXBd)


## _**Content**_
* [Article & Video on Kite Flying](http://www.nytimes.com/2014/07/15/opinion/brazil-kite-fight.html?_r=0)

## _**Sprints**_
* [Sprint 1](https://docs.google.com/document/d/1kFsRNPGWcOIMSBgbvh52xmaB7MnbSgK-gM0YnIOCIqY/edit?usp=sharing)
    * [Sprint Planning](https://docs.google.com/document/d/1kFsRNPGWcOIMSBgbvh52xmaB7MnbSgK-gM0YnIOCIqY/edit?usp=sharing)
    * [Retrospective] (https://docs.google.com/document/d/1RH5Am7IaH9OarScg6jP5pW9mblXcubr6LLm7ixCYEq8/edit)
    * [Sprint 1 Burndown Chart](https://docs.google.com/spreadsheets/d/1afMfFj4oOIY3sb4IkXSodgb4ANjW2vPJVuhpGh8pe0g/edit#gid=35396888)
    * [Demo](https://www.youtube.com/watch?v=u-5ezTnDjZg)
* [Sprint 2](https://github.com/paceuniversity/CS3892016team2/wiki/Sprint-2)
    * [Retrospective] (https://docs.google.com/document/d/18ArWp3Y2XryS3HtlxN9ifiDaD2lsUrGtkQynUMvBx1k/edit)
    * [Sprint 2 Burndown Chart](https://docs.google.com/spreadsheets/d/1xg7LZLr7Ycz81SMLMgQdz67uqI0To7f7zazsYG-odhM/edit?usp=sharing)
    * [Demo] (https://youtu.be/m9YlUPa7gQw)
* [Sprint 3](https://github.com/paceuniversity/CS3892016team2/wiki/Sprint-3)
    * [Sprint 3 Burndown Chart](https://docs.google.com/spreadsheets/d/1d9KlbKz5mgwSyV-j84fsp7DXvhkD1OieQi2cYSR8zoU/edit#gid=0)

## _**Process Reflection**_
[Process Reflection](https://docs.google.com/document/d/1q5vHGQ6443gjTlVGzauRKJV7RF3YNNN5vtE8yILxTfE/edit?usp=sharing)

## _**Communications**_
To communicate, our team (in order) used Face-to-face/Class time, [Slack](https://cs3892016.slack.com/messages/team_2/), SMS, and email.

## _**Tools**_
*List of all tools for the project organized by Project Management, Technical and Communications tools*  
Tools used so far are:  
* Prototyping
    * [POP](https://popapp.in/) (Prototyping on Paper) app
    * [proto.io](https://proto.io/)
* Time Management
    * [Toggl](https://toggl.com/)
* Images
   * [Imgur](http://imgur.com/)
   * [123RF](http://www.123rf.com/)
   * [Icons Design](https://design.google.com/icons/)
   * [Iconfinder](https://www.iconfinder.com/)
   * [Clipart](https://openclipart.org/)
* Project Development
    * [Android Studio](http://developer.android.com/tools/studio/index.html)
* Project Management
    * [GitHub](https://github.com/)
    * [Google Docs](https://www.google.com/docs/about/)
