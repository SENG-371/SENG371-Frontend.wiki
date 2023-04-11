# Continuous Integration/Continuous Deployment Pipeline:
![Continuous Integration_Continuous Deployment Pipeline_](https://user-images.githubusercontent.com/118778100/231257294-a65600ff-6d61-4ae2-b5c2-62779609ec77.png)

For our project, we have implemented Continuous Integration/Continuous Deployment (CI/CD) using GitHub Actions and Github Pages. These tools were chosen for their easy integration with Github, which we were already committed to using as our repository for this project.

GitHub Actions allows us to automate what happens when code is pushed to either one of our GitHub repositories for both the frontend and backend. This means that we can automatically test or build all code as soon as it enters the repository. For the frontend, we are using Github Action workflows of node.js.yml and npm-publish.yml. The node.js.yml workflow is responsible for installing the proper node dependencies to ensure the project can run cleanly. The npm-publish.yml workflow is responsible for running tests and publishing a package to GitHub using npm publish. 

Github Pages give us a simple way to deploy the frontend of our project. It allows us to attach our deployed frontend directly to our Github repository. Using these specific tools instead of other similar tools has made it very simple to set up automation and deployment for our project.

Our team did talk about some of the other options, like Jenkins, Travis CI, CircleCI, and Bamboo, all having similar functionality to Github actions. With any of the tools previously listed, we could still create custom workflows to automate building, testing, and deployment. We chose to go with GitHub actions as it allowed everything to be centralized in one place, and it had functionality for the requirements introduced in milestone two. Additionally, using Github required the least complexity of learning and setting up the previously listed options. 


[Back to Home](Home)