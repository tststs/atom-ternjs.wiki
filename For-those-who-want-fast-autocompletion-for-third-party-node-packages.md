### What's the deal?
As many of you know, most of us have to exclude node_modules folder or atom-ternjs crashes due to number of files it has to analyze. If you don't, ternjs becomes very laggy and you may experience a lag while typing, and sometimes Atom crashes. I think it is caused because atom-ternjs is trying to analyze every file in node_modules (it doesn't have to!), so I decided to create a few rules and the results are very promising.

### 
Please keep in mind that latest version of atom-ternjs doesn't work well with this quick fix, so I use 0.12.2, it's the most stable version I tried as of now.

### Why would I want to do this?
After you apply this quick fix, you'll be able to get autocompletions for every node package you use and all of your project files and ternjs will get faster. At least it was my experience, so I wanted to share it with you.

**Step 1. Create your .tern-project file**

Please keep in mind that yours may be different from mine in terms of plugins you use.

```json
{
  "ecmaVersion": 5,
  "libs": [],
  "dontLoad": [],
  "plugins": {
    "node": {},
    "node-express": {},
    "requirejs": {},
    "angular": {},
    "modules": {},
    "es_modules": {},
    "doc_comment": {
      "fullDocs": false
    }
  }
}
```

**Step 2. Get all directories that are available in node_modules.**

The small script below will list all directories in a list, compatible with our JSON file, seperated by comma.
I used Node's filesystem, so don't forget to include it, like below.

```
var fs = require('fs');
```

```
app.get('/dirr', function(req, res) {
  function getDirectories(srcpath) {
    return fs.readdirSync(srcpath).filter(function(file) {
      return fs.statSync(path.join(srcpath, file)).isDirectory();
    });
  }

  console.log(getDirectories("node_modules").length);
  for (var y = 0; y < getDirectories("node_modules").length; y++) {
    console.log('"node_modules/' + getDirectories("node_modules")[y] + '/**/*.js",');
  }
});
```

**Step 3. Last one, I promise!**

Now, you're going to copy and place all of them into **dontLoad** part (don't forget to remove the last comma, since we used a loop, there'll be extra comma at the end of the list), but please keep reading. Before you paste these into dontLoad, you also should add the files that are below at the top of the dontLoad, so ternjs won't have to analyze these files either.

    "node_modules/**/*.md",
    "node_modules/**/*.json",
    "node_modules/**/*.npmignore",
    "node_modules/**/*.yml",
    "node_modules/**/*.markdown",
    "node_modules/**/*.jshintrc",
    "node_modules/**/*.tgz",
    "node_modules/**/*.txt",
    "node_modules/**/*LICENSE",
    "node_modules/**/*license",
    "node_modules/**/*AUTHORS",
    "node_modules/**/*Makefile",
    "node_modules/**/*stylus",
    "node_modules/**/*LICENSE-MIT",

Are you all set? Now there's just one thing, we need to remove the packages we use from the final list. I use 13 packages but I had to remove 14 packages since one of the packages I use (bookshelf) is dependent to another package (knex). You may want to check it out.

This is my first contribution in here, feel free to edit or remove the page if you think it's not useful.