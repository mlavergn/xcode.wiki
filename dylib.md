# dylib

Apple uses .dylib as it's dynamic library extension (vs .so / .dll)

## Viewing exports

The standard objdump can dump the export table:

```bash
objdump -t Demo.dylib

```

or the standard nm tool can be used:

```bash
nm -a Demo.dylib
```

## Dependencies

The macOS otool can dump the external dependencies:

```
otool -L Demo.dylib
```