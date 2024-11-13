The front-end of Quarrel was made using the vue framework. This allows us to create a tree like structure for our page components. The components are called vue's.

# Signup and Login pages

## Overview

The Log-in/Sign-up functions are combined on one page. If the user already has an account, they can log-in by entering their username and password on the log-in side and clicking the Log In! button. This routes the user to the home page. If the user has forgotten their password, they can click the "forgot password" button. If all fields have not been filled out, then an error message will display that prompts the user to fill out all fields. 

If the user does not have an account, they can choose a username and password and enter their email in the sign-up section. Once this is complete, they can click the "Sign Up!" button which will route the user to the home page. There is code in place to verify that all fields have been filled out and that the password and confirm password fields match. There is an error message that will display to inform the user if one of the fields have not been filled out or the passwords do not match or if there was a problem with the authentication on the API. 

>NOTE:
> Email is not logged in the database and that information is lost after signing up.

## Persistent access

The login/signup screen uses the Web-storage API to store the user's session-id on their machine. This ID will be used on other pages to fetch user specific information and create content from the API.

> WARNING!:
> The user's session-id is their user-id. This is a security risk and will be changed at a later date

# Navigation Bar

## Overview

The Navigation Bar is shown to the left of the Web-page on a variety of different pages, notably the home and explore pages. It is used to navigate between pages such as the home, explore, create, messages, and profile pages.

# Right Side Section

## Overview

The right side section is shown to the right of the home page. It contains a search bar to search for users, a box that contains suggested trending topics, and a box that contains suggested users to follow.

## Search Bar

The Search Bar allows for the user to input a string to search for users. When the search button is clicked, the search bar redirects to a search page that displays users based off what was typed in the search box. Clicking on one of the displayed users brings the current user to that displayed user's profile page.

## Follow Suggestion Box

The Follow Suggestion box suggests 3 random users for the current user to follow. It shows the suggested users' profile pictures and usernames. Clicking on a suggested user brings the current user to the suggested suer's profile page.

# Home Page

## Overview

The Home Page displays the feed in which posts appear. The posts are fetched form the API and displayed randomly. The posts contain a message and may optionally contain an image. Other information such as the amount of likes, views, and replies a post is displayed at the bottom of the post. Only a max of 10 post are fetched at a time. After the posts a random batch of arguments are displayed on the page, the user can click on the argue button to navigate to the argue page or click on one of the vote buttons to vote in an argument. 

# Welcome Page

## Overview

This page is called when the website is first requested. There is general information about the site, \At the bottom of the page, there is a button that routes the user to the Log-in/Sign-up page.

# Create Page

## Overview

Users can generate a post or argument that is then sent to the API. The atomic elements that exist in post and arguments is the comment and the hyperlink(optional). Once these are filled out, the user is brought back to the home-screen and can see their post(if it is randomly selected). If the user selects argument, then they can enter each of the teams into the fields and click submit. 

# Reply Page

## Overview

When the user selects reply or argue in one of the posts or arguments in their feed, they are redirected to this page. They can fill out the text box with their reply and click submit, their reply will appear at the bottom of the page. If they are replying to a post, then their reply will show up as either blue or red. If they are replying to an argument, they can select which team they are on and their reply will show up in that color. 

# Profile Page

##  Overview

The profile page can be accessed via the navbar. Once the user has navigated to the profile page, they will be able to see the information they are logged in with. If they have followers, that number will be displayed on the followers button. Their user name and bio if it has been specified will display above that. There is also space for a profile picture and background image. The default for these is an image of Dr. Bowman. There are three buttons on this page. One accesses the edit profile page, one accesses a list of people that you are following and one accesses a list of your followers.

# Edit Profile Page

## Overview

The edit profile page allows the user to change aspects of their profile that will be visible to both them and other users. They will be able add hyperlinks to images that they would like to represent their profile and background pictures by clicking on the upload images in the position of where the profile and background images would go. They may also fill out the fields (name and or bio) to alter their name and bio. Once they are satisfied with their changes, they may click save to save these changes to the database and return to the profile page. If they would not like to save their changes, then they can simply click "back" and they will return to the profile page without completing any changes. 

# followers/following

## Overview

The followers and following pages display a list of all of the other users that the user logged in is either following or has following them. The items in this list will be able to be clicked on which will navigate the user to their friend's profile page. Once they are finished, they can click the back button to return to their profile page. There is also a search bar at the top of the page so that the user can search through their followers. 