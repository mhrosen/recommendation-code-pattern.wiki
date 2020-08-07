### IBMCodeContent
Use this file to gather the content required for the pattern overview. Copy this draft-patten-template.md file, replace with your own content for each of the sections below, and attach your file to the GitHub tracking issue for your pattern.
For full details on requirements for each section, see "Write a code pattern overview" on w3 Developer: https://w3.ibm.com/developer/documentation/write-code-pattern-overview/

## Create a Recommendation System
Provide a suggested short title with a maximum of 10 words. The short title must start with a task- or goal-oriented verb; for example, "Build" "Create" "Detect" "Analyze" "Implement" "Write". You can include technologies (e.g. "blockchain"), but no product names.
Create a Recommendation System 
## Create a Recommendation System Using Watson Studio and Connecting to Python
Expand on the short title, focusing on open source or generic tools and programs. Include IBM product names only if that product is required in the pattern and cannot be substituted.
Create a Recommendation System using Watson Studio 
Author
Provide names and IBM email addresses.
- Madeline Rosenberg mhrosen@ibm.com

## URLs
- https://github.com/IBM/bee-travels-recommendation-service
"Get the code": Provide the link to GitHub repo for the code.
GitHub URL
Summary
Expand on the long-title and provide context; This summary of the pattern will help the audience decide whether they should keep reading. The summary will be used to create the meta-description and excerpt, so be concise (2-3 sentences) and use keywords throughout.
This code pattern teaches how to create a recommendation model with mock transactions from a small data set of travel itinerary purchases using Watson Studio and connected to a Node.js application. The service will provide recommendations for hotels and car rentals via Node.js RESTful APIs using Kubernetes on IBM Cloud.
Technologies
Provide the broad categories of technology used or demonstrated in your pattern. IBM Developer uses a standard list of essential and trending technologies identified by OMs, editors, and stakeholders. The first technology that you list will be considered the primary technology.
To view all components see https://developer.ibm.com/technologies/.
Artificial Intelligence
Containers
Microservices
RESTful APIs
Description
Tell the story of your code pattern: describe the problem and who might encounter it; why is your pattern the right way to overcome the challenge? Highlight interesting code features and wherever possible, describe real-world situations where a developer will benefit from using the pattern. DO NOT include detailed technical steps, instructions, and commands; they will be provided in the readme file for your code.
Recommendation systems personalize a user’s transaction experience, making it easier to find the most relevant products and services for their needs. The recommendation system employs collaborative learning strategies, recommending based on similar users’ purchases, to draw the user into relevant content and promote business revenue generation. Using k-means unsupervised learning approach, we can take a historical dataset and place each point into a cluster grouped by similar features. With Watson Studio we can take a new data point, find a representative cluster and give a recommendation based on the most popular selection of that cluster. The recommendation system connects to an isolated Python service via RESTful APIs. At the same time, developers can connect this microservice to others in their application with Docker and Kubernetes.
The recommendation system for this code pattern compares the location a customer is traveling to and how many days in advance the booking takes place to similar past purchases to present the car rental or hotel reservation that best represents the customer’s preferences.


There are two notebooks available in this code pattern. The models train on a small data set that totals more than 1.6M+ samples.
The first model trains on a data set with user transactions of hotels with the following variables:
Id: (type string) the customer ID of travelers with new and/or historical purchases
Ex: b02b9dc9-673b-468f-ba2f-296d88e44429
group: (type integer) the number of days before departure that the traveler books the hotel binned into categories 1-5 where:
1 represents < 3 days in advance    
2 represents 3-6 days in advance
3 represents 7-14 days in advance
4 represents 15-29 days in advance
5 represents 30 or greater days in advance
nimbus-elites, elegant-enigma-alliance, urban-lifestyle: (type integer) hotel chain companies containing 1 or 0 where:
1 represents the hotel chain was booked during a transaction, for each transaction (row of data) there is only one chain booked
0 represents the hotel chains that were not booked during a transaction
budget, luxury, comfort: (type integer) hotels are labeled by these user priorities, containing 1 or 0 where:
1 represents the priority booked during a transaction, for each transaction (row of data) there is only one priority selected
0 represents the priorities that were not booked during a transaction
The other model trains on a data set with user transactions of car rentals with the following variables:
Id: (type string) the customer ID of travelers with new and/or historical purchases
Ex: b02b9dc9-673b-468f-ba2f-296d88e44429
group: (type integer) the number of days before departure that the traveler books the car binned into categories 1-5 where:
1 represents < 3 days in advance    
2 represents 3-6 days in advance
3 represents 7-14 days in advance
4 represents 15-29 days in advance
5 represents 30 or greater days in advance
rent-pad, capsule, rentio, chakra, carlux: (type integer) car rental companies, containing 1 or 0 where:
1 represents the rental company was booked during a transaction, for each transaction (row of data) there is only one rental company booking
0 represents the rental companies that were not booked during a transaction
sedan, suv, hatchback, muscle, crossover, convertible, sports: (type integer) car body type, containing 1 or 0 where:
1 represents the body type purchased, for each transaction (row of data) there is only one body style given 1
0 represents the body styles that were not booked during a transaction
basic, luxury, comfort: (type integer) car style, containing 1 or 0 where:
1 represents the style purchased, for each transaction (row of data) there is only one style give 1
0 represents the styles that were not booked during a transaction
Flow
Provide a draft architecture diagram followed by the flow steps; the architecture diagram needs to show a complete set of people, components, and technologies covered by your pattern; add numbers to the diagram that correspond with the written flow steps. The flow steps provide the details of what happens at each stage, and the tasks performed by each component or technology; these are not steps to reproduce the code, but a description of the architecture of the code.
Upload a draft architecture diagram to this issue. Remember to include numbers in the diagram to represent the flow steps that you provide below the diagram. A graphic designer will use your draft to create the production-ready image.
