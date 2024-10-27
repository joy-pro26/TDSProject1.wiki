# Welcome to the TDS Project 1 wiki!

In this repository, we present the study of Chicago-based GitHub users who possess over 100 followers. This study looks at their profiles and publicly available repositories. The purpose of this study is to examine their activities, contributions, and skills by systematically organizing the information by utilizing the GitHub API. 
The data has been logically arranged in two files: users.csv - This file describes the profiles of users, which cover: 
* Username and Full Name: The names used to identify each user.
* Company: The cleaned company names where they work. No leading symbols, no excessive whitespaces and converted in upper case. 
* Location: Chicago. 
* Bio: Provided to us by the user, a small piece of information about him or her. 
* Public Repos, Followers, Following: Information about each user’s contribution, public as well as follower network. 
* Hireable and Email: These two columns depict if they are seeking employment and contact details if provided. 
* Created Date 

Rerepositories.csv – this file includes the details for each user in users.csv up to 500 most recent public repositories.
* Repository Name: Complete name with the username last (i.e. johndoe/project1). 
* Created Date, Language, Stars, Watchers: Date when the repository was created, the language used, and the popularity of the repository, respectively. 
* Features and License: Which features work such as who can edit, project boards and wikis et cetera, and what kind of license for the repository.

The following steps are performed from the collection of data down to uploading the final files to a GitHub repository:

## Step 1: Identify and select appropriate Tools 

Different Tools and programming languages can be used. In this project Python and related libraries are uses
Tools & Soaftware Programs : Python,Panda Google Colab, Excel etc.
## Step 2: Create GitHub Repository
Create a new GitHub repository, say TDS Project1, where the project files will be stored.
It should be initialized with a README for documentation purposes.
## Step 3: Collect User Data from GitHub API

Retrieve users in Chicago with over 100 followers using GitHub's REST API.  For Authentication create a GitHub API token to prevent rate limits and allow for pagination if one is dealing with large amounts of data.
For setting up PAT(personal access token) refer the following link
https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens
Endpoint: Utilize the /search/users endpoint with parameters such as q=location:Chicago followers: >100 to filter and search for users in Chicago that have over 100 followers.
See the following example how to access data using api end point
https://api.github.com/search/users?q=location:%22Chicago%22+followers:%3E100
 
https://api.github.com/users/cwarden/repos
 
For each user, gather information using the endpoint /users/{username}, fetch fields: login, name, company, location, email, hireable, bio, public_repos, followers, following, created_at.
Save all this information to a file called users.csv, formatting properly, for example, converting boolean data into true and false, replacing nulls with empty strings, clean up the name of companies.
## Step 4: Get Repository Information of Each User

Fetch the list of public repositories for every user in users.csv using the /users/{username}/repos endpoint. To do so, pagination should be applied to collect the 500 most recently updated repositories for each user. Extract and retain in repositories.csv the following fields: login full_name created_at stargazers_count watchers_count language has_projects has_wiki license.name Ensure the coherence of all data coming from doing the following:
Convert booleans to true and false. Fill in missing fields as empty strings. Store each repository associated with its user's login.
## Step 5: Clean the Data and Format It

Company field cleaning in users.csv:
Strip leading @ symbols, trim whitespace and convert names to uppercase.
Validate CSV files by reviewing a sample to make sure all the required fields have been correctly filled and formatted.
Make use data field holding Boolean is converted true-false and null value false
## Step 6: Create Documentation

Create a README.md file detailing:
Approach, Insights and any action points.
Describe the data in users.csv and repositories.csv.
Any supporting code and/or analysis artifacts if you chose to support the deliverable with additional components.
## Step 6: Upload Files to GitHub

Commit and push users.csv, repositories.csv, and README.md to the main branch of the Github repository.

