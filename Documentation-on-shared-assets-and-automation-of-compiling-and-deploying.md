# Documentation on shared-assets and automation of compiling and deploying

## Why we are using shared assets?

Shared Assets are necessary because most of the themes, images, validations and even animations are already made and pushed to the github NYULibraries/nyulibraries-assets repo. These are a common standard across all NYU Libraries websites and we need to maintain that standard. Also any changes in that must also reflect in our website. So we need to create an automated process to get those themes and scripts which is SCSS and Coffee-script onto the Siteleaf server automatically.

## How we automate compiling ?

Siteleaf only supports nomal WEB languages (no preprocessing required) like Javascript, CSS and (new) Liquid. Hence all our NYU Library assets need to ported from Coffee-Sript to Javascript and SCSS styling sheets to CSS.

Now since we need to automate the process in Jenkins for any change and our limitations are to Jenkins and Ruby.

Hence I found Guard to be the best option. Guard is a command line tool to easily handle events on file system modifications. Best part of it is if it is left to and we change a Coffee-Script or SCSS, the change is automatically reflected in the equivalent JS or CSS file respectively.

There will be a seperate documentaion for Running Guard.


## How we automate testing ?

We are gonna test out the compiled javascript code by writing up test cases for expected input and probable output for each functionality of the code and then automate that process in jenkins to test it out everytime the Coffeescript code is compiled to javascript and pushed to siteleaf repo.

## How we automate deploying ?

We are going to make recipes in ruby using the capistrano 2.15 version strictly. All the process will be written in different and distinct recipes including cloning from github repo (everything that siteleaf needs i.e. shared assets, all the stuff from library.nyu.edu repo), Compiling the stylesheets using guard , then pushing to siteleaf. All this will be done via Jenkins.


## How we will use these together to deploy to Siteleaf/CMS ?

Since all of the automation tasks will be written in capistrano we can automate it using Jenkins. So for any major update we can run a simple command on jenkins to start these recipes and one by one it'll automate the entire process. Since siteleaf is a standalone system it's working won't be affected by any of these tasks and it'll reflect the changes automatically when the theme is pushed into it.

## What this will allow us to accomplish ?

All this gives us the following:

1. Accurate and efficient Work-flow
2. Maintainability
3. Future-Proof
4. Can be even taught to non-developers if it is necessary.
5. Uniformity.
6. Eases up our tasks in the future. Kinda like click a button and everything just happens.
7. It is pretty awesome.

