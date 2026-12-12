# 2.11 My dev environment

For this exercise, I chose my own project called Study Tracker.
I have several courses at the same time, and sometimes it is difficult to keep track of all the deadlines and credits.
The application has a React frontend, a Node.js backend and a MongoDB database.
I used a Dockerfile with two stages to build the application.
The first stage builds the frontend, and the second one runs the backend together with the built frontend.
I also used a docker-compose.yml file to run the application and the database in separate containers.
For MongoDB, I used a volume to keep the data even if I remove and recreate the containers.
This makes it easier for me to run the project without installing MongoDB separately on my computer.
To start everything, I use the following command from the project folder:

    docker compose up --build
    
