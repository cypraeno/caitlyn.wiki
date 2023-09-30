# Docker Local Development Guide

## Seting up Docker

First go to https://hub.docker.com/ and make an account, next send your username to the discord where connor will add you to the docker repo.
Once given access to the repo log in to your docker account, click on your username and then my profile which is on the top right of the navbar; once there go to the contributed tab and you will see the repo that you have been invited to join, click on it and copy the docker pull command that you see, you will need that command for later.

Next download docker dekstop from here: https://www.docker.com/products/docker-desktop/
Also download the docker vs code extensions called, dev containers and docker.

## Making Code Changes
Please refer to this guide for pushing changes during Docker development!

### Step 1: Push changes to image
`docker pull connortbot/caitlyn-mcrt`
After making your code changes and testing them well with compiled tests, you can push it to the the new image if you want other people to work on it. Docker images are meant for universal testing.
```
docker commit d6ab53182febb27ace1692f6dd138182b4d49df556b094e5df8f657be3dab227 connortbot/caitlyn-mcrt:latest
docker push [OPTIONS] connortbot/caitlyn-mcrt:latest
```
This will push any changes you've made to a NEW image called latest. (and will deprecate the previous one).

### Step 2: Pushing changes to GitHub
Since you will be pushing changes through HTTPS, GitHub will require a fine-grained key.
You can get this from **Settings > Developer Settings > Personal Access Tokens > Fine-Grained Tokens**. Ensure that the key you generated is under the "cypraeno" resource ownership. Ensure that you have added all the necessary permissions.

`git add .`
`git commit -m "commit_comment"`
`git push origin BRANCH_NAME`

You will be prompted with a username and password. Put your normal username and the key generated from the fine-grained personal access token.

And you have successfully pushed your changes!


## Docker Tags
Whenever you start working on a project within a branch, create a unique docker tag for yourself. For example, on the CUDA branch make a CUDA-main on docker and then for your own work also make a CUDA-YourName and then connect it to CUDA-main such that all your commits will be committed to CUDA-main. Be careful of merge conflicts if multiple people are working on the same main branch, so work on different files.

NOTES:
- It may not be possible to grant cypraeno fine grained access tokens for anyone other than connortbot, because that is the only Admin on the repo. Otherwise, it's possible that it will work for just connortbot and haenlonns, since they are team admins. 