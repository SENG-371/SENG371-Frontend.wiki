![Continuous Integration_Continuous Deployment Pipeline_](https://user-images.githubusercontent.com/118778100/222979723-404cbbc4-5135-4e2a-92dd-7aa97548fda5.png)

# Frontend:

### Github actions 

Github Actions is a powerful tool that enables us to automate tasks when code is pushed to our Github repository. This means that we can automatically test or build all code as soon as it enters the repository. Github Actions was chosen because we were already committed to using Github as our repository for this project, which made setting up Github Actions very simple. While other continuous integration services could have been chosen, they would have required much more work to initially set up.

We are using Github Action workflows to automate testing and building of our project. The workflows we have set up for the frontend include `node.js.yml` and `npm-publish.yml`. The `node.js.yml` workflow is responsible for installing the necessary node dependencies to ensure the project can run smoothly, while the `npm-publish.yml` workflow runs tests and publishes a package to Github using `npm publish`.

By automating these tasks, we are able to significantly reduce the amount of manual work required to test and build our project. This ensures that our code is always of the highest quality and that any issues are identified and resolved quickly. Our developers are able to focus on creating new features and fixing bugs, rather than worrying about mundane and repetitive tasks.

Github Actions has proven to be a valuable asset to our development team and we are excited to continue utilizing its capabilities throughout our project.

### Github pages 

When it comes to deploying the frontend of our project, GitHub Pages is the solution we have chosen. With its simple implementation and integration with GitHub, it provides us with an easy way to attach our deployed frontend directly to our GitHub repository.

We chose GitHub Pages for deployment for a number of reasons. First, it integrates seamlessly with GitHub, which is where we are already hosting our repository for this project. Second, its user-friendly interface makes the deployment process straightforward and stress-free. Additionally, GitHub Pages offers a variety of customization options, allowing us to tailor our deployment to our specific needs.

By utilizing GitHub Pages for deployment, we are able to streamline our workflow and simplify the process of hosting our frontend. This ultimately allows us to focus our efforts on building and improving our project, rather than getting bogged down in the details of deployment.

Overall, we are confident that our choice to use GitHub Pages for deployment is the right one. Its ease of use, integration with GitHub, and customization options make it the ideal solution for our project's needs.

# Backend:

Our backend workflow is essential for ensuring our project's smooth operation. Specifically, we use a singular workflow called django.yml, which is responsible for upgrading to the latest version of pip and installing all the dependencies outlined in the requirements.txt file. This ensures that our project has the latest version of pip and all the dependencies it needs to function properly. Additionally, the workflow will run the tests found in [manage.py](http://manage.py/), which helps us identify any issues and fix them quickly.

By automating these tasks, we are able to significantly reduce the amount of manual work required to test and build our project. This saves our developers time and allows them to focus on creating new features and fixing bugs, rather than worrying about mundane and repetitive tasks.


[Back to Home](Home)