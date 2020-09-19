# Getting started 
---------------------------------
 1. Set up development environment
---------------------------------

Make sure you have NPM, Maven, and GIT installed:
* https://www.npmjs.com/get-npm
* https://maven.apache.org/install.html
* https://desktop.github.com/

Chose an IDE (both Visual Studio Code and Community are free)
* https://code.visualstudio.com/download
* https://visualstudio.microsoft.com/vs/community/

-- If you have an old version of NPM installed then you may want to update your global packages with this command:

npm update -g

---------------------------------
 2. Pull the demo project source code
---------------------------------
Download or checkout the markcop project to your local computer:

https://github.com/USLOGCOP/markcop.git

---------------------------------
 3. Install the app on your computer
---------------------------------

-- Open a terminal to the root of the application directory you just checked out. 
   - Windows tip: "Shift-Rightclick" on a folder to get an option to open a terminal straight there. 

-- Then run this command:
npm install

-- If it works, it should take a while.
-- In the meantime open up the source code in your IDE.
-- You can quickly open this project in VS Code with the command:

code .

---------------------------------
 4. Run the app on your computer
---------------------------------

-- Open a terminal to the source root directory (Ctrl-~) and run:

./mvnw

-- NOTE: 
-- Let this maven wrapper script finish before you run the next command.
-- Otherwise you could have a race condition with two webpack builds. 

-- This command starts a node server that hosts the Spring application (including the front end).
-- After it finishes you can test your app at:

 http://localhost:8080/

-- Then open a new terminal (Ctrl+5) and run:

npm start

-- This command will host your front-end seperately with 'hot-deployment' enabled.
-- As you change front-end code, your web browser will automatically update.
-- Your browser should automatically open when finished. If not, try:

 http://localhost:9000/

---------------------------------
 Running Tests
---------------------------------
-- verify dependencies
./mvnw verify

-- backend unit tests
npm test
npm run test

-- end-to-end UI tests w/ protractor
npm run e2e

---------------------------------
 Packaging
---------------------------------
-- Update bundled dependencies (vendors)
-- NOTE: don't do this while your code is 'running'.

npm run webpack:prod

-- Create JAR:
./mvnw -Pprod clean verify

---------------------------------
 Test the release
---------------------------------

java -jar target/*.jar


# Deploying changes to Heroku
-----------------------------------------
What is Heroku? (https://www.heroku.com/)
-----------------------------------------
- Platform as a Service (PaaS) with generous 'free for dev' features. 
- Less configuration and app-server control than Azure (good and bad).
- Seems to shut down app server when 'idle' and can take a minute to start up on access.
- Seems to deploy and run faster than Azure.

NOTE: It's best to push new projects to an existing github repo before configuring heroku deployment.

To Install Heroku CLI:
https://devcenter.heroku.com/articles/heroku-cli

-- LOGIN
heroku login 

----------------------------------------------------------------------------------
How to deploy a *NEW* app to Heroku (don't do this more than once per app)
----------------------------------------------------------------------------------
-- NOTE: This will create a new application instance on the Heroku platform for the logged in user.
-- Run this command from the application root.
-- This will start a wizard to help you configure the pipeline.
-- When prompted for conflicts press "a" [all]

jhipster heroku

Troubleshooting: If things went very bad, run: heroku buildpacks:clear

-----------------------------------------
How to push commits to trunk then deploy to PROD (commit -> push -> build -> deploy)
-----------------------------------------
-- NOTE: This command assumes you have master (trunk) checked out in your current workspace/terminal.
-- It also assumes that you have run the generator on the machine you are executing this command from. 
-- If you have not, you will need to follow the instructions for creating a Heroku remote.
-- https://devcenter.heroku.com/articles/git#for-an-existing-heroku-app

git push heroku master

-----------------------------------------
How to push branch commits to heroku master then deploy master to PROD
-----------------------------------------

git push heroku <branch_name>:master

-----------------------------------------
Other Helpful Heroku CLI-Commands
-----------------------------------------

-- Open a browser to your heroku app 
heroku open

-- Monitor heroku (app-server) logs from a terminal
heroku logs --tail

-- Delete app from heroku app server
heroku apps:destroy

-- !! RESET FAILED HEROKU INITIAL DEPLOYMENT !!
heroku buildpacks:clear
jhipster heroku


# Appendix 1 - Other general notes

-----------------------------------------
JHipster (https://www.jhipster.tech/)
-----------------------------------------
The initial structure of this app was created and configued by JHipster.

Here is some of what it takes care of:
- pom.xml for spring
- package.json for angular
- spring security (inc. content security policy)
- services and rest controllers
- adds an opinionated code formatter (https://prettier.io/)
- API audit capability (https://swagger.io/)
- ORM and caching configurations

-----------------------------------------
JHIPSTER Tips/Tricks
-----------------------------------------
-- Manually import JHIPSTER entity files
jhipster import-jdl <filename.jdl>

-- If you want to create your own JHipster application and then deploy it to Azure
-- generate an Azure CI/CD pipeline:

jhipster ci-cd

-- !!! [WARNING] the above command does NOT cause a prod artifact to be generated by default !!!
-- !!! to generate prod artifacts, add the script from Appendix 4 to azure-pipelines.yml !!!

-- Turn off mock data generator:
remove 'faker' from dev context in application-dev.yml

-----------------------------------------
Visual Studio Code hotkeys
-----------------------------------------

Open a resource ("Ctrl-R" in eclipse):
Ctrl-P

-- open/toggle console
Ctrl-~ 

-- new split console
Ctrl-5

Find / Search in open file:
Ctrl-F

Global Find / Search (all files):
Ctrl-Shift-F

Quick GIT push:
Ctrl-Shift-P

-----------------------------------------
GIT-CLI Install Tips
-----------------------------------------

0. Check your version of powershell

	Get-Host | Select-Object Version

1. Update Powershell (if < ~v5 or you want the latest):

	https://github.com/PowerShell/PowerShell#get-powershell

2. Install GIT SCM for windows (for GIT BASH)
	
	https://gitforwindows.org/

3. Install 'posh-git' (console enhancement module with auto-completion)

	PowerShellGet\Install-Module posh-git -Scope CurrentUser -AllowPrerelease -Force

4. Add posh-git module import command to default terminal profile for your user and all hosts (console, integrated scripting environments (ISE), etc)

	Add-PoshGitToProfile -AllHosts

-----------------------------------------
GIT CLI - Helpful Commands
-----------------------------------------

-- Show all remote origins (repositories connected to the current workspace)
git remote show origin

-- Create a new branch and switch to it
git checkout -b <new_branch_name>

-- Switch back to master ('trunk') or another branch
	-- NOTE: When you switch branches, Git resets your working directory to look like it did the last time you committed on that branch. 
	-- Make sure you've committed your changes and/or none of your workspace changes conflict with the branch you're switching to. Otherwise look into git "Stashing and Cleaning"
	-- https://git-scm.com/book/en/v2/Git-Tools-Stashing-and-Cleaning#_git_stashing

git checkout master

-- merge fix/feature branch to master ('trunk') or another branch

git checkout master
git merge <branch_to_merge>

-- remove (delete) temporary or hotfix branch when finished and no longer needed.
git branch -d <branch_to_delete>

-- update branch with changes from master
git checkout <branch_to_update>
git merge master


---------------------------------
Add a new runtime dependency
---------------------------------

npm install --save --save-exact [package]

Example:
npm i --save azure-maps-control azure-maps-drawing-tools azure-maps-rest

Other Examples:
npm install --save azure-maps-control
npm install --save azure-maps-rest
npm install --save-dev --save-exact jest-diff@20.0.1

---------------------------------
Create a new Angular component
---------------------------------

 ng generate component <new_component_name>

-- examples:
ng generate component maps
ng g c module-name/component-name

---------------------------------
MYSQL
---------------------------------

#If you accidentally lock the DB by killing the server when it's got the lock

UPDATE DATABASECHANGELOGLOCK SET LOCKED=0, LOCKGRANTED=null, LOCKEDBY=null where ID=1;

-----------------------------------------------
NPM
-----------------------------------------------
-- check which global packages need updating:
npm outdated -g --depth=0

-- To update all global packages:
npm update -g

-- To update a single global package:
npm update -g <package_name>

# Appendix 2 - Add Azure Maps to an Angular 10 project

Step 1: Install packages (~3):

	npm i --save azure-maps-control azure-maps-drawing-tools azure-maps-rest

Step 2: Add reference to minified JS and CSS in vendor.ts and vendor.css

	// vendor.ts:
	// Import Azure Maps source from node_modules
	import 'azure-maps-control/dist/atlas.min.js';

	// vendor.css
	// Import Azure Maps stylesheets from node_modules
	@import '~azure-maps-control/dist/atlas.min.css';

Step 3: Create Angular Component

	ng g c <new_component>

Step 4: Create instance of atlas.Map and authenticate with your Azure Maps primary key.

	// Add this to the component's ngOnInit() handler
    // Initialize a map instance.
    this.map = new atlas.Map('map', {
      center: [-118.270293, 34.039737], zoom: 14,view: 'Auto', renderWorldCopies: false, showLogo: false, showFeedbackLink: false, showBuildingModels: true,

      // Add your Azure Maps key to the map SDK. Get an Azure Maps key at https://azure.com/maps. NOTE: The primary key should be used as the key.
      authOptions: {
        authType: atlas.AuthenticationType.subscriptionKey,
        subscriptionKey: this.key,
      },
    });

Step 5: Add map element to component HTML template.

    <div id="map"></div>

-------------------------------------------------------
-- BONUS STEPS to get it working on an actual server --
-------------------------------------------------------
Step 6: Disable CORS (cross origin request security)

	application.yml -- jhipster:cors:{...}

Step 7: Add exception to content security policy configuration chain in SecurityConfiguration.java i 

	Copy working security config from other project where it worked.
	(TODO: Add better info)

# Appendix 3 - Add Leaflet.js Maps to an Angular 10 project 
Reference: https://blog.mestwin.net/use-leaflet-in-your-angular-8-project-for-interactive-maps/

Step 1: Install packages (~3):

	npm install leaflet
	npm install @asymmetrik/ngx-leaflet
	npm install --save-dev @types/leaflet

Step 2: Add LeafletModule to imports in app.module.ts:

import { LeafletModule } from '@asymmetrik/ngx-leaflet';
@NgModule({
  imports: [
    ...,
    LeafletModule,
  ],
  declarations: [MainComponent, ...],
  bootstrap: [MainComponent],
})

Step 3: Add Leaflet CSS to vendor.scss:

	// Import Leaflet.js Map stylesheets from node_modules
	@import '~leaflet/dist/leaflet.css';

Step 4: Add Leaflet images to webpack.common.js:
	...,
    new CopyWebpackPlugin({
        patterns: [
            { from: './node_modules/leaflet/dist/images/', to: 'assets/' },
            ...
        ],
    }),
    ...

Step 5: Create component, add map to component, etc...


# Appendix 4 - Generate 'artifact' for Azure deployment
Update production build and CI/CD scripts to create a .jar package

---------------------------------------------------------------------------------
edit: pom.xml (add between <build> and <defaultGoal>)
---------------------------------------------------------------------------------

<finalName>app</finalName>

---------------------------------------------------------------------------------
edit: azure-pipelines.yml (copy to end & replace <app_name> with your app's name)
---------------------------------------------------------------------------------
      #----------------------------------------------------------------------
      # Production build 
      #----------------------------------------------------------------------
      - script: ./mvnw package -Pprod -DskipTests
        displayName: 'BUILD: creating production build'
      - task: CopyFiles@2
        inputs:
          SourceFolder: 'target'
          Contents: '*.jar'
          TargetFolder: '$(Build.ArtifactStagingDirectory)'
      - task: PublishBuildArtifacts@1
        inputs:
          pathtoPublish: '$(Build.ArtifactStagingDirectory)'
          artifactName: <app_name>

---------------------------------------------------------------------------------
