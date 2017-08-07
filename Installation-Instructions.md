Create new GitHub repository.
Adjust GitHub developer settings to include Netlify as an OAuth provider.
Setup a Netlify dashboard.
Enable continuous deployment by connecting Netlify to the correct GitHub repository.
Add OAuth client id and secret to the Netlify project under "Access"
Create an index.html page in the root directory.
Add the css and js files for Netlify into the index.html page.
Create an admin folder in the root directory of your site.
Add a config.yml file inside the admin folder.
` config.yml template
  -------------------
  backend:
  name: github
  repo: owner-name/repo-name # Path to your Github repository
  branch: master # Branch to update`
