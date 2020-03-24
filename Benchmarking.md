### The `prism-auto` script

The PRISM distribution includes a script (in `etc/scripts`) called [`prism-auto`](https://github.com/prismmodelchecker/prism/blob/master/prism/etc/scripts/prism-auto) designed to facilitate [benchmarking](Benchmarking) and [regression testing](Regression-Testing).
It is used to automatically run a set of calls to PRISM (or any other executable that accepts the same inputs).

Typically, each call to PRISM requires a model file and a properties file containing one or more properties.
`prism-auto` runs in one of two modes. The first (the default) is for _benchmarking_, which usually runs multiple properties against multiple models.
The second is for _regression testing_ and usually checks one or more models, each with an associated properties file -
for example, a model `model.nm` and properties file `model.nm.props`. The latter is enabled using the switches `-m` (or `--matching`), to find matching model/properties files, and `-t` (or `--test`), which performs regression testing. See the section [Regression Testing](Regression-Testing) for details.

### Benchmarking with `prism-auto`

The basic usage of `prism-auto` for benchmarking is just:

```bash
prism-auto model.nm
```

This finds any properties files in the same directory as `model.nm` and calls PRISM to check each one against the model.

