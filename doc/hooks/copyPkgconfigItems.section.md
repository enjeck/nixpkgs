# `copyPkgconfigItems` {#copypkgconfigitems}

`copyPkgconfigItems` installs the pkg-config files listed in the `pkgconfigItems` variable into `lib/pkgconfig` during the post-install phase.

Use this hook when you define pkg-config (`.pc`) metadata with `pkgconfigItems`, for example with `makePkgconfigItem`.
Add it to `nativeBuildInputs`, the input list for tools used while building the package, and list the entries in `pkgconfigItems`:

```nix
{
  stdenv,
  copyPkgconfigItems,
  makePkgconfigItem,
}:
stdenv.mkDerivation {
  nativeBuildInputs = [ copyPkgconfigItems ];

  pkgconfigItems = [
    (makePkgconfigItem {
      name = "mylib";
    })
  ];
}
```

Each entry in `pkgconfigItems` may be a path to a `.pc` file or a derivation.
For a derivation, the hook installs every `*.pc` file under its `lib/pkgconfig` directory.

The files are installed into the `lib/pkgconfig` directory of the package's `dev` output.
The hook runs `substituteAllInPlace` on installed `.pc` files, so `@var@` placeholders are expanded.

Set `dontCopyPkgconfigItems` to `1` to disable the hook.
