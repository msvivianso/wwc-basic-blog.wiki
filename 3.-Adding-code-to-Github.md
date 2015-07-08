## Section 3: Adding your code to GitHub

What if we want to store all of our code in a centralized location? We can move our project to GitHub, which is a git repository hosting service. To add our code to Github, we will first need to create a new repository (or project).
- Navigate to your github profile
- Click on the *Repositories* tab
- Click the green *New* button to create a new project
- Enter a name for your project where it says *Repository name*
- Click the green *Create Repository* button

You have already created a git repository on your computer, so now we just need a way of linking your local git repository with your Github account. To do this, in the terminal we can execute the command:

```bash
$ git remote add origin <github project url>
```

You can find your ```github project url``` on the Github project page once you have created a new repository.

In git, ```remote``` just refers to a "remote" location where your code exists, a centralized location somewhere other than your own computer. In this case the remote is referring to Github. By running the above command, we are adding a remote location called ```origin``` which points to the project url in Github.

To then add our code to our remote location in Github we can run the following command:

```bash
$ git push -u origin master
```

This promotes your code from your local computer to your project created in Github. The ```-u``` option sets the ```git push``` command to push your code to the ```origin``` from ```master```. ```origin``` is the name we gave to our remote repository in Github and ```master``` is just a name referring to the git repository we are working from on our own computer.

If we refresh our Github project page, we should now see our code has been added to Github!