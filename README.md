# SBA Title: 
SBA Build a RESTful Server 


# Date Completed: 
January 14, 2026

# Project Description: 
 
For this project, I built the core backend of a "movie finder" API. This API does not store data itself but instead it acts as an intermediary, fetching movie information from a public, external movie database. This backend included route handling, interaction with an external service and managing configuration securely. 

# Links, Usage, and Instructions:

1. To setup you must install dependencies.
npm install init -y dotenv axios

2. You must create a '.env' file in the root of your directory and include the following:
PORT=3001
OMDB_API_KEY=your-api-key-here

If you need a key, you can submit your email and retrieve one via the link. http://www.omdbapi.com/apikey.aspx 

3. You'll need to start the server. The server should be running on localhost:3301.
npm start

4. Use the browser to do searches on the endpoints
API Endpoints: 

GET /api/search 
example: http://localhost:3001/api/search?title=Batman

Get /api/movies/:id
example: http://localhost:3001/api/movies/tt0468569

Technologies Used
Node.js
Express.js
Axios
dotenv


# My process:
My process started with assessing the requirements and revisting the code that was provided during class. I rewatched the video from class which led me to other videos that gave me some different perspectives on routes and why breaking up the code from server.js makes sense. I used paper to map out the structure and flow before I started coding.
 

# My reflection:

Shockingly I don't think this module was too difficult to grapsp. I'm not saying I understand it 100% but I get it somewhat. Some of the syntax is new but thats just research. I also have to remember to put the correct files in the gitignore file. I think I need more practice so I can really see how the frontend and the backend connect.


# Acknowledgments:
Our class instructor really laid out what to do to successfully complete this task. I really appreciate the time he took to answer questions and show how to do things many times. 
Discord group discussions: My classmates provided some really good videos and resources. Class zoom recordings with Tishana and Bryan.Youtube: Imaginary Engineering, Angle Brace, Webstylepress, Bro Code, Code Stoic and dozens of other youtube channels suggested by instructors and classmates.


# Resources:
Class videos of lessons taught and activities from class. 
learnjavascript.online 
https://react.dev/reference/react/useState
https://react.dev/reference/react/useCallback
https://react.dev/reference/react/useEffect
https://react.dev/reference/react/apis
https://www.geeksforgeeks.org/reactjs/how-to-create-a-food-recipe-app-using-reactjs/
https://matthieubertrand5.medium.com/build-a-recipe-app-fetching-api-using-react-443658f38064
https://devhints.io/reac
stackoverflow.com/sort-an-array
Discord group discussion 

# Troubleshooting:

If you encounter any errors, try deleting node_modules and reinstalling.

rm -rf node_modules
npm install

Be sure that you're in the correct directory before running commands. (recipe-discovery)

You can also try refreshing your browser.