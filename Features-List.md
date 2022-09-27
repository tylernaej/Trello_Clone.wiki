List of Features will go here! 

# Features

***

![image](https://user-images.githubusercontent.com/104518737/192602598-fe22be22-c766-40d3-a857-ba4fcc8785fc.png)

***

## 0. Create a New Account, log in, log out, and demo log in

* Users will be able to create a new account though a sign-up process if they don't already have one.
* Users can log into their previously created account.
* Users can log out at any time. 
* For demonstration purposes, users can log in as a demo user to better understand site functionality. 

## 1. Create Workspace Structure

* Logged in users will be able to create, update, read, and delete Workspaces, Boards, and Lists.
* A Workspace represents the overarching housing for a team or a development process. A workspace can be segregated into smaller sections called Boards.
* Many boards can belong to one Workspace. A user can create boards to house many Lists. A Board represents a function or goal of the Workspace.
* Users will be able to create many Lists on each Board. A List will be used to list out actions (feature 2) that need to occur while working towards the goal.
* Users can archive a Workspace, Board, or List which will on-archive Cascade to it's children. 

## 2. Create Cards

* A user can create any number of cards. Cards must be assigned to a list and represents a single action or responsibility.
* A user can add detailed information to a card like due date, etc to track progress. 
* A user can move a card between lists. This will update the association in the backend and will persist. 
* A user can delete or archive a card. 

## 3. User Associations

* In addition to creating user profiles, users can be assigned to a card or to a workspace.
* A detailed view of all workspace members will be viewable.
* A detailed view of all card members will be viewable.

## 4. History logs

* Any basic action such as creating a Workspace or Card, Moving a card between lists, or adding a member to a Workspace will create an history log.
* History logs will be displayed in the form of a string and will show some basic detail about what action occurred.
* History logs could be associated to any of these: Workspace, Board, List, Card, and User - and may be associated to multiple. 
* A History log can be read for a specific user, Card, etc. 

