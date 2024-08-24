# Introduction

I am the one that designed this project to fit the needs of Melomania. This document will describe how I thought this project should be handled. This project was at first thought very differently than it was created. There were a lot of problems but everything was solved without being changed too much.

# How it was designed

This app was thought by the 3 of us that were designing the project. We tried to make sure to create what we thought necessary at first. The way we have done it was trying to list the pages and endpoint necessary for the app to work correctly. Once we had all of these we designed the database to fit the needs of our app.

We obtained this document at the end of this work.

[cahier des charges](https://github.com/user-attachments/files/16662557/cahier-des-charges-1.pdf)

We managed to create something that would guide us and that was really helpful. Of course we had to modify a lot of different things but we could keep what we had mainly done. 

# How this app is supposed to be developed

## Debug

To debug this app you'll find the logs at ~/logs/prod on the server.
You can see the request and their error code that were sent from the front.
And you will see the requests that were sent to the back.

To see if a mail was sent you can go to `Track delivery` and verify if it was really sent.

## Startup

After intalling dependencies just run `npm run dev` on back and front and it should work. Verify that you filled the .env files with what is needed. Verify that you started and connected the database.
