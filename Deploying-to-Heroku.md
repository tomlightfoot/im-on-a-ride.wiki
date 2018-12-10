To deploy a front end app to Heroku, you would run 'npm run build' from the within the client directory. A build folder and index.html file would be created which would contain all the build components needed for Heroku to build a front end app. However we can get Heroku to build this for us when it deploys the app by doing the following:

In our server.js file, we currently tell the app to use port 5000, this is the port we use to run the app locally. As we are deploying to Heroku we would need to include 'process.env.PORT' in the port variable, this way we can use one port when running the app locally, and one for when we deploy.

We also need to include the following code:

Checks to see if the node environment is in production.
    
    if(process.env.NODE_ENV === 'production'){


Sets a static folder which will load the client/build folder.

    app.use(express.static('client/build'));


The * means get anything that does not go to the api files (these have not been set up yet, however this code will go below any GET or POST requests we do to our api for working with the DB.
     
    app.get('*', (req, res) => {


Response will be to load the index.html file from within the client/build directory.

     res.sendFile(path.resolve(__dirname, 'client', 'build', 'index.html'));
     });
    }


So the full code should look like this:

      const express = require('express')
      const app = express();

      // Serve static assests if in production
        if(process.env.NODE_ENV === 'production'){
      // Set static folder
        app.use(express.static('client/build'));

      app.get('*', (req, res) => {
        res.sendFile(path.resolve(__dirname, 'client', 'build', 'index.html'));
        });

      }

      const port = process.env.PORT || 5000;

      app.listen(port, () => console.log(`Server started on port ${port}`));


To create the post build script we would now need to go into our package.json (in our main directory - not in the client directory) and add the following into the scripts:

     "heroku-postbuild":"NPM_CONFIG_PRODUCTION=false npm install --prefix client && npm run build --prefix client"

After installing Heroku CLI , we can run the following commands in the command line:

From our main folder, in the terminal run:

- heroku login (this will then ask you to reconfirm your heroku login details)
- heroku create (this will create an app on the heroku website for you to use)

Go to Heroku in the browser and click on the app they have just built, then click 'deploy'. Heroku gives you some guidelines on the next steps to deploy, from the command line you would type:

- git add .
- git commit -m 'your commit message here'
- heroku git:remote -a 'this is where you would type the name of the app they have given you'

- git push heroku master (This will then build and deploy your app ) 


Whilst learning the MERN stack on a previous project, we came across a series of youtube tutorials from Traversy Media. We used part 8 of this series to learn how to deploy to Heroku.