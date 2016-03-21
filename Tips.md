NPM
---
 * Unless you're writing a node package/server/project, keep your `package.json` minimal by just initialising with `echo '{}' > package.json`
 * Hide annoying npm warnings about missing fields in your minimal `package.json` by setting `npm set loglevel error`
 * DO NOT trust downstream dependencies with minor patches, you should pin your dependencies.  Have `--save` do this by setting `npm config set save-prefix=''`
 * And yes, the old "disable your progress bar for 2x install speed increase" appears to be true folks: `npm config set progress=false`