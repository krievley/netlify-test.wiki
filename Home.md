# Overview
Overall using Jekyll and Netlify was very easy. Jekyll was installed as a ruby package, and Netlify can be added by including a single css file and js file on the page you wish the CMS to reside. That being said, you need a dedicated GitHub account for each user, which could get pricey depending on the organization size. I am also concerned that data is being saved in a publicly accessible way. Some research should be conducted to find the best way of security the data files from the public.

## Purpose/Scope
This repository will be used to test the Netlify CMS with Jekyll and GitHub pages. 

## Limitations
Media files do not save locally.
Files save in the markdown language.
Must use a front end framework like Jekyll to render markdown into html.
Will need team training on this Netlify and Jekyll.

## Costs
GitHub account with private repository: $7 - $21+/user.
Time to train on Markdown, Netlify, and Jekyll.

## Requirements
1. GitHub Account
1. Ruby
1. Jekyll
1. Netlify Dashboard

## Installation
1. Install Ruby on local computer if not already installed.
1. Begin a Jekyll project.
1. Create new GitHub repository.
1. Attach the Jekyll project to the new GitHub repository.
1. Adjust GitHub developer settings to include Netlify as an OAuth provider.
1. Setup a Netlify dashboard.
1. Enable continuous deployment by connecting Netlify to the correct GitHub repository.
1. Add OAuth client id and secret to the Netlify project under "Access"
1. Create an index.html page in the _site/admin directory.
1. Add the css and js files for Netlify into the index.html page.
1. Add a config.yml file inside the _site/admin directory. 
1. Enable 'editorial workflow' in the config.yml file.
1. Create at least one collection to run the CMS.
