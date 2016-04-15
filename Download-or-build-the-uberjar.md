You can build Drake from source, which is the preferred way to run the most
up-to-date version, or you can [download a prebuilt uberjar](https://github.com/Factual/drake/releases/download/v1.0.3/drake.jar), which may not be the most recent version of Drake.

Following are instructions for building from source. Drake is a Clojure project, so you will need to have [leiningen](https://github.com/technomancy/leiningen).

#### Clone the project:

```bash
$ git clone git@github.com:Factual/drake.git
$ cd drake
```

#### Build the uberjar:

```bash
$ lein uberjar
```

### Run Drake from the uberjar

Once you've built or downloaded the uberjar, you can run Drake like this:

```bash
$ java -jar drake.jar
```

You can pass in arguments and options to Drake by putting them at the end of the above command, e.g.:

```bash
$ java -jar drake.jar --version
```