![Continuous Integration_Continuous Deployment Pipeline_](https://user-images.githubusercontent.com/118778100/222979723-404cbbc4-5135-4e2a-92dd-7aa97548fda5.png)

Frontend:

Github actions - Github actions allows us to automate what happens when code is pushed to our github repository. This means that we can automatically test or build all code as soon as it enters the repository. Github actions was chosen as we were already committed to using github as our repository for this project, and this makes using github actions very simple to set up. Other continuous integration services could have been chosen, but much more work would have been required in order to initially set these up.
We are using Github Action workflows in order to automate the testing and building of our project. We have two workflows set up for the frontend: node.js.yml and npm-publish.yml. node.js.yml is responsible for installing the proper node dependencies to ensure the project can run cleanly. npm-publish.yml is responsible for running tests and publishing a package to github using npm publish.

Github pages - Github pages gives us a simple way to deploy the frontend of our project. It gives us the ability to attach our deployed frontend directly to our github repository. Similarly to github actions, github pages was chosen due to its easy integration with github. We are already committed to using github for our repository for this project, so using github pages was the obvious choice for deployment.

Backend:

Github actions - Github actions allows us to automate what happens when code is pushed to our github repository. This means that we can automatically test or build all code as soon as it enters the repository. Github actions was chosen as we were already committed to using github as our repository for this project, and this makes using github actions very simple to set up. Other continuous integration services could have been chosen, but much more work would have been required in order to initially set these up. We are using Github Action workflows in order to automate the testing and building of our project. Our singular backend workflow is django.yml, which is responsible for upgrading to the newest version of pip, and installing all the dependencies listed in the requirements.txt file. Then, the workflow will run the tests found in manage.py.


[Back to Home](Home)