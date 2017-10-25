Welcome to the dxp-questions-ui wiki, maintainer!

Here's all you need to know about maintaining this repo.

## Documentation

The documentation is built using the following npm modules
- `jsdoc-to-markdown` which renders the src/index.js 
- `markedpp` which renders the readme.md from the readme.mdpp preprocess file, adding json/html snippets, TOC, and API 

Any time you update the following files, you will need to rebuild the documentation.
- snippets/json/*
- snippets/html/*
- readme.mdpp
- src/index.js

You can rebuild the documentation with `npm run docs`
## Git commit messages

## Releasing
```bash
npm run release
git push --follow-tags origin master
```

This will kick off a Travis CI build that will deploy to AWS S3, npm and Github Releases.

## Build configuration

