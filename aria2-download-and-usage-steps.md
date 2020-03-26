**Download Movies from internet using aria2 [Windows and Linux]**

**For Windows:**
1. Go to this link: [https://github.com/aria2/aria2/releases/tag/release-1.35.0](https://github.com/aria2/aria2/releases/tag/release-1.35.0)
2. Download the required win version.
3. Extract it in some local directory. Add the Path of that local directory to the environment variable of your system. 
4. Follow how to use provided at the bottom of this page

**For Ubuntu:**
1. sudo apt-get install aria2
2. Thats it.

Linux user can customize it a little bit as follows:
`alias aria2c='aria2c -c -x16 -s16 -m0'`   Add this line at the bottom of your .rc file. (for example bashrc or zshrc)

**How to download movies using aria2:**

Search movies using this URL format in google:

`“YOUR SEARCH TERM HERE” -inurl:(htm|html|php|pls|txt) intitle:index.of “last modified” (mkv|mp4|avi|mp4|webm)`

You will get search results similar to the below picture:
![links from google](https://github.com/ddeka0/random_programs/blob/master/links.PNG)

Select your required file form the directories or available links:

![](https://github.com/ddeka0/random_programs/blob/master/links2.PNG)

![](https://github.com/ddeka0/random_programs/blob/master/links3.PNG)

Once you decide what file to select (based on size,format etc.), then copy the link for that file as shown below:

![](https://github.com/ddeka0/random_programs/blob/master/link4.png)


Now open a terminal in Ubuntu or command prompt in windows and type the following:

`aria2c your-copied-link`    and  (dont press enter too hard!)

Thank You !

