If you want to create a new wrapper for our pipelines you need to:

Create a new branch with a informative name following the convention `{type}/{wrappername}`
```
$ git checkout -b visualization/boxplot
```
Create your wrapper under the inside `steps/{type}/{wrappername}` directory
```
$ mkdir -p steps/visualization/boxplot
```