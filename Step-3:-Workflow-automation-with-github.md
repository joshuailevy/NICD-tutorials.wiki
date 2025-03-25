As public health researchers, we often first develop a script or pipeline, and then want use it whenever new data comes in. Fortunately, github has developed some nice functionality to support this. 

On github, automated workflows are written in YML format. In our workflow file (e.g., `automation.yml`). We generally start out by first naming the script 
```
name: GitHub Actions Demo
```
And then stating on what commands we want to allow to initiate the script. To trigger a run whenever a "push" event happens in the repository, you'd add the following
```
on:
  push:
```
There's lots of "trigger" options that can be selected for your use-case of interest. More info [here](https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/triggering-a-workflow). 

Then, you'll want to specify the task you'd like to perform. To make a simple task that just prints out "Automated hello!", you'd add:
```
jobs:

  say_hello_job:
    runs-on: ubuntu-latest
    steps:
      - name: Install
        shell: bash -l {0}
        run: echo "Automated hello!"
```
But any bash command could be used here. For more info, check out the github documentation [here](https://docs.github.com/en/actions/writing-workflows/quickstart).