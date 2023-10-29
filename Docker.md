# Docker Local Development Guide

## Setting up Docker

First go to https://hub.docker.com/ and make an account, next send your username to the discord where connor will add you to the docker repo.
Once given access to the repo log in to your docker account, click on your username and then my profile which is on the top right of the navbar; once there go to the contributed tab and you will see the repo that you have been invited to join, click on it and copy the docker pull command that you see, you will need that command for later.

Next download Docker Desktop from here: https://www.docker.com/products/docker-desktop/
Also download the Docker VSCode extensions called, dev containers and docker.

## Environment Setup
To ensure that you're working on our repository, run:
`docker pull -a connortbot/caitlyn-mcrt`

We personally use the Docker extension on VSCode, as that opens a separate window allowing us to see all active containers, images, and repositories. However, you can also just use your OS terminal or the Docker app.

You will see a list of tags all corresponding to a branch and personal developer images. For example:
- `CUDA-sam`
- `CUDA-latest`
- `shutter-saai`
- `shutter-latest`
etc.

The **latest** branch is the most updated version in active testing. On our RenderTeam, members can push to this branch after they are satisfied with the changes on their own `BRANCH_NAME-MEMBER_NAME` tag.

```docker run IMAGE_ID```

This will run a container copy of the image, allowing you to edit files and code "locally". Most images already have CMake setup fully to allow quick compilation.

## Making Code Changes
BEFORE YOU MAKE ANY CHANGES, RUN `git pull` on your branch.
Once you've made valuable changes, here is the next process. On our RenderTeam, we have a testing phase and a review phase.
If your changes are ready, push your changes to the `BRANCH_NAME-latest` tag. There, the team can enter the testing phase on everyone's final product.
After this is tested, it can then be pushed to the github corresponding branch and enter review phase. 

### Pushing changes to a specific Docker image
```
docker commit CONTAINER_ID connortbot/caitlyn-mcrt:TARGET_IMAGE
docker push [OPTIONS] connortbot/caitlyn-mcrt:TARGET_IMAGE
```
The `CONTAINER_ID` is the one that you've been making changes to.
This will push any changes you've made to a NEW image called `TARGET_IMAGE`. (and will deprecate the previous one, renaming to <none>).

### Pushing changes to this Github repo
Each docker tag is inherently linked to a caitlyn branch on creation when we run `git pull .....` initially. For example, a `CUDA` tag will be attached to the CUDA branch.

Since you will be pushing changes through HTTPS, GitHub may require a fine-grained key.
You can get this from **Settings > Developer Settings > Personal Access Tokens > Fine-Grained Tokens**. Ensure that the key you generated is under the "cypraeno" resource ownership. Ensure that you have added all the necessary permissions.

1. `git add .` for adding all files
2. `git commit -m "commit_comment"`
3. `git push origin BRANCH_NAME`

You may be prompted with a username and password. Put your normal username and the key generated from the fine-grained personal access token.
And you have successfully pushed your changes!