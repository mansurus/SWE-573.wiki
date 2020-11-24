## 1.Introduction
The document is a Software Requirements Specification document for a web application. This document will list purpose, scope, functional and non-functional requirements of the project. The project is prepared for the SWE 573 course of Boğaziçi University.
### 1.1 Purpose
The purpose of this project is to build a web application that will show the data, that is searched as keyword by the users, under the Covid-19 subreddit of Reddit.  

### 1.2 Scope
The expected users of this web application might be the instructor of the SWE-573 course or other CMPE instructors, researchers, as well as any other students enrolled in the same course, who are willing to use it. The application will show the data related to Covid-19 coming from Reddit, in human readable format. The application will help users collect and list data easily, on the condition that a keyword is typed into a search-bar to be searched under Covid-19 subreddits. Users will have their own profiles after they sign-up. The main page of the application will show search history and historical data(results of the searches) will be stored. Users will be able to search anything that they think is related to the topic Covid-19 with options such as trending/hot topics or latest topics, and they will also be able to define the number of results that they want to be listed as trending or latest.

## 2.Requirements
### 2.1 Interface Mockups
Users will be able to list comments depending on the search criteria they will choose. In the right side of the main page, users will also be able to see graphical data about Covid-19 cases coming from another API. Under this panel, users will be able to search keyword from WikiData, and see the results. 

![](https://i.hizliresim.com/cuVdff.png)

New users will be able to create new accounts. 

![](https://i.hizliresim.com/IUJ982.png)

User sign-in page is as following:

![](https://i.hizliresim.com/ozloiU.png)
### 2.2 Functional Requirements
* FR1 - Users will be able to create new accounts.
* FR2 - Users will be able to search specific data on Reddit about Covid-19.
* FR3 - Users will be able to choose specific criteria on how to list the data. 
* FR4 - Users will be able to determine the number of search results.
* FR5 - Users will be able to change the graphic type that they want the data to be shown as.
* FR6 - Users will be able to download the image file of the data graphical data.
* FR7 - Users will be able to search any keyword on WikiData.
* FR8 - Users will be able to redirect to Wiki page of the related keyword search.

### 2.1 Non-functional Requirements

* NFR1 - ReactJS or VueJs can be used for front end.
* NFR2 - Python-Django can be used for backend and database connection.
* NFR3 - PostgreSQL and MongoDB can be used as database system.
* NFR4 - Documentation of the project will be on [GitHub Wiki.](https://github.com/mansurus/SWE-573/wiki)

## 3.Process Model
As an incremental development will happen throughout the course of the project, one of the agile methodologies will be used. Each iteration of progress will happen every 3 weeks until the end of the semester.

