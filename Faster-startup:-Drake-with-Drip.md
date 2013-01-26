The JVM startup time can be a nuisance. To reduce startup time, we recommend using the way cool **Drip**:

First, install [Drip](https://github.com/flatland/drip).

Next, create a startup script that uses Drip to run Drake. Save this...

```bash
#!/bin/bash
drip -cp $(dirname $0)/drake.jar drake.core $@
```

...into a file called `drake`, somewhere on your path (e.g., ~/bin). Then do `chmod 755 drake`. Move the Drake uberjar to be in the same directory.

Now you can just type `drake` to run Drake from anywhere, Drake will run with Drip, and you should notice much better startup times.


