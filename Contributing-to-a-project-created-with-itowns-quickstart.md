# Clone the project branches

```
#!/bin/bash
set -e # exit on error

PROJECT="sealevel"
USERORG="itownsResearch"
ORIGIN="https://github.com/$USERORG/$PROJECT.git"

mkdir $PROJECT
cd $PROJECT
git clone $ORIGIN --branch master --single-branch master
git clone $ORIGIN --branch itowns --single-branch itowns
cd itowns/ && npm install && npm run prepublishOnly; cd ..
cd master/ && npm install
```

# Code and test locally

```
npm run start
```

# Publish the demo
```
npm run deploy
```
