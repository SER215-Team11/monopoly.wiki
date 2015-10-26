When everyone is contributing to one project, issues can come up. When a project is in its early stages, the code base is a moving target, which creates a lot of misunderstandings. It's not uncommon for collaborators to clobber each others' work accidentally as a result.

The main way teams help avoid this issue is by creating separate branches for whatever issues they're working on. When a contributor has finished, the branch is merged back into the main branch. Github introduces a system that makes it easy for fellow collaborators to review a branch and make comments before the branch is merged. These are called pull requests.


###Branches
Before working on a feature or a bug, a collaborator should create a new branch where work will be done. How you do this will depend on what Git tool you're using. As an example, this is how you do it on command line:
```
git checkout -b category/description
```
Standard branch naming conventions dictate that the first part should be a category (feature, bugfix, documentation), a slash, and a very short one-to-three-word description of the change.

You can then make commits as usual. Make sure that when you push, you push to your branch and *not* the master branch. Pushing directly to the master branch will circumvent the entire code review process and is usually bad. On the command line, you can push to your branch by doing the following:
```
git push origin category/description
```

Then, once you've pushed all your changes into the branch, you can create a pull request on the Github website. At least two other contributors should review your change and give their approval before it gets merged. If it is a big change, everyone should give it a look.

###Unit Testing
If you write some code that contains a fair amount of functionality that could be broken, it's a good idea to write a unit test for it. Look at the existing unit tests for examples on how to do this.