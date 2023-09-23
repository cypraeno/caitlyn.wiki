# Docker Local Development Guide

## Seting up Docker


## Making Code Changes
Please refer to this guide for pushing changes during Docker development!

### Step 1: Push changes to image
After making your code changes and testing them well with compiled tests, you can push it to the the new image if you want other people to work on it. Docker images are meant for universal testing.
```
docker commit d6ab53182febb27ace1692f6dd138182b4d49df556b094e5df8f657be3dab227 connortbot/caitlyn-mcrt:latest
docker push [OPTIONS] connortbot/caitlyn-mcrt:latest
```
This will push any changes you've made to a NEW image called latest. (and will deprecate the previous one).

### Step 2: Pushing changes to GitHub
Since you will be pushing changes through HTTPS, GitHub will require a fine-grained key.
You can get this using 