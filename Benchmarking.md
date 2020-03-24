### The `prism-auto` script

The PRISM distribution includes a script (in `etc/scripts`) called [`prism-auto`](https://github.com/prismmodelchecker/prism/blob/master/prism/etc/scripts/prism-auto) designed to facilitate [benchmarking](Benchmarking) and [regression testing](Regression-Testing).
It is used to automatically run a set of calls to PRISM (or any other executable that accepts the same inputs).

Typically, each call to PRISM requires a model file and a properties file containing one or more properties.
`prism-auto` runs in one of two modes. The first (the default) is for _benchmarking_, which usually runs multiple properties against multiple models.
The second is for _regression testing_ and usually checks one or more models, each with an associated properties file -
for example, a model `model.prism` and properties file `model.prism.props`. The latter is enabled using the switches `-m` (or `--matching`), to find matching model/properties files, and `-t` (or `--test`), which performs regression testing. See the section [Regression Testing](Regression-Testing) for details.

### Benchmarking with `prism-auto`

Consider a directory containing two PRISM model files, `model1.prism` and `model2.prism`,
and two properties files, `p1.props` and `p2.props`.
The basic usage of `prism-auto` for benchmarking is just:

```bash
prism-auto model1.prism
```

This finds any properties files in the same directory as `model1.prism`
and calls PRISM to check each one against the model.
You can also see what would be run with this command using the `-e` (or `--echo`) switch:

```bash
prism-auto -e model1.prism
```

which would print:

```bash
prism model1.prism ./p1.props
prism model1.prism ./p2.props
```

In fact, `prism-auto` can take multiple files or directories as arguments.
For directories, it will scan for all models in directory (be default, recursively).
So the following are equivalent here:

```bash
prism-auto -e .
```

```bash
prism-auto -e model1.prism model2.prism
```

and would execute:

```bash
prism ./model1.prism ./p1.props
prism ./model1.prism ./p2.props
prism ./model2.prism ./p1.props
prism ./model2.prism ./p2.props
```