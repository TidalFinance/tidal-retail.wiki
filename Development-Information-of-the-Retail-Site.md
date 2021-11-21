# Framework

The project is built with Angular 6. We didn't use the newest Angular.Js, but the one we are most familiar with.

To install:

`npm install -g @angular/cli@6.2.3`

To change any code in the project, just clone it to your local repository, change and preview with:

`ng serve`

To build the project (as production) into static HTML files, you can run:

`ng build --prod`


# Project Settings

Most of the project's related parameters are at:

`src/environment/environment.ts`

and

`src/environment/environment.prod.ts`

The former contains the non-production mode parameters, and the latter contains the production mode parameters.


# Deployment

You can either use https://vercel.app/ (which is preferred by us), or upload the built HTML files to any hosting website.


# General Information About the Code

1. Angular manages modules of the web product as components. For example, files under src/app/buy-deposit/* are the component of the pop-up window where user deposits assets.

2. app.component.html and app.component.ts is the root component of the webapp.

3. api.service.ts connects to API which provides the transaction history.

4. contract.service.ts connects to the smart contracts with web3.js library.