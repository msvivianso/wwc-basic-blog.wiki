## Section 4: Working Together from an Existing Repository

We are going to switch gears a little and work off of an existing HTML project we have created for this workshop. Let's split up into groups of 2 or 3. We will be working from the **wwc-basic-blog** repository at the top of this tutorial.

#### 4.1 Getting the Code

We will want to start by making a copy of [this code](https://github.com/msvivianso/wwc-basic-blog) into our own Github account. At the top right corner of the project page you will see a button that says *Fork*.

Go ahead and click on *Fork*. This will copy the code from Vivian's Github account to your own Github account.

Now within your group of 2 or 3 people, choose one Github account to work off of together. You will then need to add your team members as collaborators to your Github project. Navigate to the **wwc-basic-blog** project, click on *Settings* on the right hand side, and then click *Collaborators* on the left. Search for your team members by their Github username and add them to the project as collaborators.

To get the code from an existing project onto your computer you can use the ```git clone``` command. Before cloning the project, let's go back to our terminal and change directories back to our Desktop.

```bash
$ cd ~/Desktop
```

To clone the project, you need to specify the url of the project you are copying to your computer, for example:

```bash
$ git clone https://github.com/msvivianso/wwc-basic-blog.git
```

Cloning makes a copy of the project onto your computer. From now on, everyone in a team should be working from the Github project you added collaborators to. 

Go to your Desktop, open the **wwc-basic-blog** folder and double click the *index.html* file to open it in the browser.

#### 4.2 Git Workflow

We are going to go through and add some content so this basic blog page. We will use git as we go along to version and keep track of our changes.

When you are working with a team, it is good to get in the habit of following an agreed upon git workflow. For the remainder of this workshop, you should follow this git workflow when making changes to your code:

- make some changes to your code
- git status
- git add < filename >
- git status
- git commit -m "Message describing your changes"
- git pull
- git push

#### 4.3 Adding Content to the Blog

##### 4.3.1 Adding a new HTML page

Let's add a page to our blog and let's do this first part on one computer together in our teams. First, lets open the project in Sublime. You should see a folder called assets, an index.html file and a README.md. Now go to your terminal and make sure you are in the directory of the blog. If you want to check the current directory you are in you can type:

```bash
$ pwd
```

```pwd``` is another bash command that will show you your *present working directory*. You should be in the directory ```~\Desktop\wwc-basic-blog```. If you are not here then you can change directories:

```bash
$ cd ~\Desktop\wwc-basic-blog
```

Now let's create a new page for our blog so we can write about our favorite restaurants in Chicago. Remember the ```touch``` command allows you to create a new file:

```bash
$ touch favorite-restaurants.html
```

Let's go ahead and open the *favorite-restaurants.html* file in Sublime and add the basic HTML structure.

```bash
<!DOCTYPE html>
<html>
	<head>
		<title>Favorite Restaurants</title>
	</head>
	<body>
	</body>
</html>
```

If we want to use the same styling as our blog's front page we can include the *css* stylesheet called *main.css* which you can find in the *assets/stylesheets* folder. To include a *css* stylesheet you need to use the ```<link>``` tag and include it within the ```<head>``` tags of your HTML:

```bash
<!DOCTYPE html>
<html>
	<head>
  		<title>Favorite Restaurants</title>
  		<link rel="stylesheet" href="assets/stylesheets/main.css">
	</head>
	<body>
	</body>
</html>
```

```href``` specifies the location of the css stylesheet you are including in your HTML file. If you open the *favorite-restaurants.html* file in your browser, you should see a blank page. Let's go ahead and add a section to our new page with a header called *Favorite Restaurants in Chicago*: 

```bash
<!DOCTYPE html>
<html>
	<head>
  		<title>Favorite Restaurants</title>
  		<link rel="stylesheet" href="assets/stylesheets/main.css">
	</head>
	<body>
	    <section>
      		<h1>Favorite Restaurants in Chicago</h1>
    	</section>
	</body>
</html>
```

If you refresh the page in your browser you should now see the title *Favorite Restaurants in Chicago*.

This is a good point to *commit* your changes to your git repository and share your code with team members so that everyone can access these changes from their computers!

**Note:** Refer to section **4.2 Git Workflow** to remember the steps involved in committing your code to git and pushing your changes to Github.

Following this workflow, let's first check the current status of our git repository:

```bash
$ git status
```

We should see that we have an un-tracked file *favorite-restaurants.html*:

```bash
Untracked files:
  (use "git add <file>..." to include in what will be committed)

	favorite-restaurants.html
```

We want to track this file and add it to staging:

```bash
$ git add favorite-restaurants.html
```

If we check the status again we can see which changes are ready to be committed:

```bash
$ git status
```

Now we can go ahead and commit those changes:

```bash
$ git commit -m "[Team Members Name] Adding a new HTML page for my favorite restaurants"
```

Our new file *favorite-restaurants.html* is now saved in our local git repository. We want to be able to share these changes with our team members and push the changes to Github. Before we push our changes, let's pull from Github to make sure our local project is up-to-date:

```bash
$ git pull 
```

Now that we know we have all of the most recent code from Github, we can push up our changes:

```bash
$ git push
```

If you refresh your Github project page you should be able to see your new *favorite-restaurants.html* file.


##### 4.3.2 Adding Content to the new HTML page

Your team should have completed *section 4.3.1* together on one computer. Now let's do some work on the same code base but from each of our own computers.

Remember, before you start making changes to the code, you should pull from Github to make sure you have all of the most recent changes:

```bash
$ git pull
```

Now all of your team members should have the new *favorite-restaurants.html* file on your computer.

Each team member should now add a section with a header containing one of their favorite restaurants in Chicago. For example:

```bash
<!DOCTYPE html>
<html>
	<head>
  		<title>Favorite Restaurants</title>
  		<link rel="stylesheet" href="assets/stylesheets/main.css">
	</head>
	<body>
		.
		.
		.

	    <section>
      		<h3>The Purple Pig</h3>
    	</section>

    	. 
    	.
    	.

	</body>
</html>
```

You should then follow the git workflow to commit your changes to your local git repository then push them to Github.

**Note:**

##### 4.3.3 Dealing with Merge Conflicts

What happens if two team members are making changes to the same file on the same line of code? How does git decide which change is correct and how to merge those changes together?

When you pull in code that has changes on the same line you have changed, git will give you a *merge conflict*. When this happens, you will need to open the file that has a merge conflict and manually choose which changes you want to be applied to the file.

##### 4.3.4 Adding Images

Each one of you should now find an image of your favorite restaurant, or favorite food on the menu, and add the image beneath the name of your favorite restaurant. You can use the example in the *index.html* file of how to add an image.

Once you've added your image, commit your changes and push them to Github.