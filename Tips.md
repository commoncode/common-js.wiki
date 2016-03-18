NPM
---
 * Unless you're writing a node package/server/project, keep your `package.json` minimal by just initialising with `echo '{}' > package.json`
 * DO NOT trust downstream dependencies with minor patches, you should pin your dependencies.  Have `--save` do this by setting `npm config set save-prefix=''`