# Updating and publishing Data-Point

## PREREQUISITES

To update and subsequently publish data-point a few things are required: 

Read and write access to the main data-point repository here

[GitHub - ViacomInc/data-point: JavaScript Utility for collecting, processing and transforming data](https://github.com/ViacomInc/data-point) 


Maintainer rights to the following libraries in npmjs (NOTE: It is NOT necessary to have access to all of these to publish the changes. You only really need access to the packages you are updating/publishing): 

Core Data-Point:  [npm: data-point](https://www.npmjs.com/package/data-point) 
Data-Point Service: [npm: data-point-service](https://www.npmjs.com/package/data-point-service/v/4.2.7-alpha.0?activeTab=versions) 
Data-Point Cache: [npm: data-point-cache](https://www.npmjs.com/package/data-point-cache) 
Data-Point Express: [npm: data-point-express](https://www.npmjs.com/package/data-point-express)  
Data-Point Codemods: [npm: data-point-codemods](https://www.npmjs.com/package/data-point-codemods)  
Bench Trial: [npm: bench-trial](https://www.npmjs.com/package/bench-trial)  


## Basic steps to update and publish

1. Clone data-point repo to local environment: 

`git clone git@github.com:ViacomInc/data-point.git`

2. In github, there is a tag for every version of data-point available in npmjs. You should identify which version you would like to update. 

Ex: at the time of this writing. Webplex is using version `data-point-service@4.2.7-alpha.0` 

3. Checkout the tag in a new branch in your local, replace `{version-tag-to-update}` with the release tag you’re updating and update `{name-of-fix-branch}` with an appropriate semantic name:

`git checkout -tag tags/{version-tag-to-update} -b {name-of-fix-branch}`

Ex:

 `git checkout tags/data-point-service@4.2.7-alpha.0 -b feat/update-ioredis-package`


4. Make changes in data-point repo 

5. Commit changes utilizing commitizen: 

`yarn commit`


6. Push changes to new branch in data-point repo: 

`git push origin {name-of-fix-branch}`

7. After the new branch is created and you’re ready to publish to NPM! 

NOTE: Before publishing please double check all your work and the current version numbers in npmjs do not collide with the suggested new versions when lerna attempts to publish

To publish you can run the following command: 

`yarn run lint && yarn jest --coverage && yarn lerna publish --conventional-commits`

The output of the lerna publish command should look something like: 

```
 yarn run v1.22.22
$ /Users/timothymahon/projects/data-point/node_modules/.bin/lerna publish --conventional-commits prepatch
lerna notice cli v3.16.2
lerna info versioning independent
lerna info publish rooted leaf detected, skipping synthetic root lifecycles
lerna info Looking for changed packages since data-point-cache@4.1.1-alpha.0

Changes:
 - data-point-express: 5.0.5-alpha.0 => 5.0.6-alpha.0
 - data-point-service: 4.2.8-alpha.0 => 4.2.9-alpha.0

? Are you sure you want to publish these packages? (ynH)
```

If all looks good then you can type y and press enter to publish the new version to npmjs. 

This command should also add a commit hash called publish with the version updates to packages.json etc. 

Example: [Publish · ViacomInc/data-point@c159b8c](https://github.com/ViacomInc/data-point/commit/c159b8cd350cf033207cd26d6fb704ca33dddd94) 


8. Finally you can validate your changes were pushed to npmjs by checking the npmjs links above. After the packages are published you’re ready to use pull them!