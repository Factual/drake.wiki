You can use Drake from your Clojure REPL, via `drake.core/run-workflow`. This will run Drake in auto mode, meaning there won't be an interactive user confirmation before running steps. Usage:

```clojure
(workflow targetv & opts)
```

Examples:

```clojure
(run-workflow "demos/factual" ["+..."])
```

```clojure
(run-workflow "demos/factual" ["+..."] :branch "MYBRANCH")
```

```clojure
(run-workflow "some/workflow.d" ["+..." "-^D" "-=B"]
              :branch "MYBRANCH" :preview true)
```

```clojure
; An empty targetv is the same as running Drake with no targets.
(run-workflow "demos/factual" [])
```

Example Lein REPL session:

```bash
drake(develop) aaroncrow$ lein repl
REPL started; server listening on localhost port 53854
drake.core=> (use 'drake.core)
nil
drake.core=> (run-workflow "demos/factual" ["+..."] :preview true)
Checking for demos/factual/workflow.d
The following steps will be run, in order:
  1: factual.out.json <- factual.in.json [forced]
nil
```

Note that log messages may not show up on the REPL.
