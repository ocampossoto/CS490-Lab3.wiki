# ASSIGNMENT 3
## Tasks:
1. Create an application which will display the desired videos based on the keywords entered by the user in the search tab (Hint: You tube API).

2. Get twitter friends list using twitter API (https://developer.twitter.com/en/docs/accounts-and-users/follow-search-get-users/overview) and visualize them through D3.JS

## Task1 : Using YouTube API to search videos.
For this application I got inspiration from the in-class programming assignment 5, Restaurants for U. Since it has similar functionality I used a similar set up for the AngularJS and html page. 
First, I had to do some research on how to use the YouTube Data API. I then came across the google APIs Explore which gave you the http get URL where you can add your own search data. All I had to do then was use the URL: "https://www.googleapis.com/youtube/v3/search?part=snippet&maxResults=20&q=search&key={API KEY}", 
to get the data from the API. But first I had to go get an API key through the Google API’s and Services. Once I did this all I had to do is retrieve the data through angular JS. 
Once I retrieved the data I needed to organize it so that the application displayed each one appropriately. I mainly focused on the video results title, video URL, thumbnails, channel id & name, and the description.  Therefore, I created a list for the videos that would then be displayed on the webpage. 
To do this I used this code: 

`var temp ={ tag: "none", title: "No Title Data", image: "none",channelId: "no data", channel_name: "No Channel Name Data", description: "Description is missing"};
//check if we have the information needed
//if so add it to the temp value
if(videos[i].id.videoId != null){
    temp.tag = "https://www.youtube.com/watch?v=" + videos[i].id.videoId;
}
if(videos[i].snippet.title != null){
    temp.title = videos[i].snippet.title;
}
if(videos[i].snippet.thumbnails.medium.url != null){
    temp.image = videos[i].snippet.thumbnails.medium.url;
}
if(videos[i].snippet.channelId != null){
    temp.channelId = videos[i].snippet.channelId;
}
if(videos[i].snippet.channelTitle != null){
    temp.channel_name = videos[i].snippet.channelTitle;
}
if(videos[i].snippet.description != null){
    temp.description = videos[i].snippet.description;
}
//push the temp value to the array
$scope.videolist.push(temp);`


In the code, I have a temporary variable to create an outline for the data I need. Then it goes through and checks if we have the video id for the video URL, thumbnail URL, channel id, channel name, channel URL, video title, and description. Followed by replacing the values for the appropriate keys. 
Finally, the web page then displays the data with the title as a link at the top followed by the thumbnail to the left, the channel name + link to channel and the description to the right. 
The webpage then looks like this.:
![](https://raw.githubusercontent.com/ocampossoto/CS490-Lab3/master/ScreenShots/Twitter_friends.PNG)

The last feature I added was the ability to look for a certain number of videos from the second search box. 

## Task 2 : Getting twitter friends and displaying them with D3.js
For this part of the assignment I had trouble understanding how to access the twitter API since the API required you to authenticate any request. So I researched how to do this and found a git hub example of a node.js server that allowed me to retrieve data from the API.
After I found this [source](https://github.com/jacobscarter/Twitter-API-with-Node-and-Express), I set up a server that would retrieve the data. I had to create the credentials using the Twitter Application Management. Where I got the credentials and plugged them into the index.js file. Then I modified the code to do a request on just the friend search and return the data. 
From there I just got the data and converted it into the tree format required for d3.js to work. I did this by having the root be the screen name of the user that was given. Next, I would put to sections verified, and unverified. Where the accounts that were verified would be put in the according section as a child.


 I then used the Tree example from [here]( http://bl.ocks.org/robschmuecker/7880033) to get a tree working with the data by putting it into a function example code into a function. This is so every time the user makes a search request they can get a new tree for the request. I ended up removing the ability to move nodes around into different positions because it was not a useful tool for this application. Finally, I made sure that the tree was displayed correctly on the webpage. The result looked like this: 
![](https://raw.githubusercontent.com/ocampossoto/CS490-Lab3/master/ScreenShots/Twitter_friends.PNG)

Some functionality I added was the ability to decided how many results they wanted to receive. 

