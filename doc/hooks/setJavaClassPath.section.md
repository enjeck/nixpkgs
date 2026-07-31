# `setJavaClassPath` {#setjavaclasspath}

`setJavaClassPath` sets `CLASSPATH` to include every JAR found in the `share/java` directory of a package's build inputs.

Use this hook when Java tools need JARs from build inputs on `CLASSPATH`.
`CLASSPATH` is the environment variable Java tools read to find classes.

Add it to `nativeBuildInputs`, the input list for tools used while building the package:

```nix
{
  stdenv,
  setJavaClassPath,
}:
stdenv.mkDerivation {
  nativeBuildInputs = [ setJavaClassPath ];
}
```

The hook checks each build input.
For each one, it appends `share/java/*.jar` files to `CLASSPATH` and exports the variable.
