# Deploy in test
## Pull the repository

Look for the cpanel tool named `git version control`. This tool allows you to manage linked repositories.

![git version control](https://github.com/Melomania-be/documentation/blob/main/images/git_version_control.png?raw=true)

For each repository : 
- Go in Manage > Pull or Deploy
- Click on `Update from remote` and then on `Deploy HEAD commit`

The repositories are now pulled and the new code is in app/back and app/front

## Install dependencies

You now need to find the cpanel tool named `Setup Node.js App`

![setup node app](https://github.com/Melomania-be/documentation/blob/main/imagessetup_node_app.png?raw=true)

For each app in the mode `Development` : 
- Go in Edit the application
- The app must be automatically stopped, if not got back to [pull-the-repository](https://github.com/Melomania-be/documentation/wiki/Deployement#pull-the-repository)
- If there are new environment variables add them
- click on `run npm install` (the app must be stopped)
- copy the link to the virtual environment at the top of the page
- connect via ssh to the server
- past the link
- now run `npm run build` and follow the instructions except for the server startup (`node index.js` or similar) 

# Deploy in prod

## Pull the repository

Look for the cpanel tool named `git version control`. This tool allows you to manage linked repositories.

![git version control](https://github.com/Melomania-be/documentation/blob/main/images/git_version_control.png?raw=true)

For each repository : 
- Go in Manage > Pull or Deploy
- Click on `Update from remote`

The repositories are now pulled

## Copy code to the prod folder

Connect via ssh to the server

For each folder in `~/prod` (`ls ~/prod`) copy the important files that needs to be persistent between versions to a safe location.
For the back the folder these files are all located in `build/uploads` :
- `cd ~/prod`
- `mkdir tmp`
- `cp ~/prod/back/build/uploads/* ~/prod/tmp -r`

Once that is done you can now erase the old version of the app and to copy the new one in with the saved files : 
- `rm -r ~/prod/back/*`
- `cp ~/repositories/back/* ~/prod/back -r`
- `mkdir -p ~/prod/back/build/uploads`
- `cp ~/prod/tmp/* ~/prod/back/build/uploads -r`
- `rm -r ~/prod/tmp`

You can now do something similar for the front folder, for now there isn't any file to save on this part.

## Install dependencies

You now need to find the cpanel tool named `Setup Node.js App`

![setup node app](https://github.com/Melomania-be/documentation/blob/main/imagessetup_node_app.png?raw=true)

For each app in the mode `Development` : 
- Go in Edit the application
- Stop the app
- If there are new environment variables add them
- click on `run npm install` (the app must be stopped)
- copy the link to the virtual environment at the top of the page
- past the link in your ssh console
- now run `npm run build` and follow the instructions except for the server startup (`node index.js` or similar) 
