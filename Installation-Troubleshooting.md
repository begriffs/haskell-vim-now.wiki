### Cabal build errors

The trickiest part of the installation is building the shared binaries like `codex` and `goc-mod`. Although the installer builds them each in their own Cabal sandbox it can run into problems if there are too many packages installed globally. Global packages are shared with sandboxes and affect the Cabal planner.

To see what packages you have installed, run `ghc-pkg list`. You shouldn't have more than these base packages installed globally:

> Cabal, array, base, bin-package-db, binary, bytestring,
containers, deepseq, directory, filepath, ghc, ghc-prim,
haskell2010, haskell98, hoopl, hpc, integer-gmp, old-locale,
old-time, pretty, process, rts, template-haskell, time,
transformers, unix

If you have others, get rid of them with `ghc-pkg unregister`.

### Stalled installation

If the installation stops while building `ghc-mod` and uses the CPU but makes no progress then you're probably running it with too little memory. If you're using a virtual machine try bumping the memory to at least two gigabytes for the duration of the installation. If you cannot control the available memory, try creating a swap file as discussed [here](http://stackoverflow.com/a/13106205/3102996).

### Vim can't infer any types

Vim uses ghc-mod to analyze types in your source files. This relies on your project being built with Cabal's `--enable-test` flag. You may need to recreate your sandbox and rebuild with this option.

### The type highlighting is misplaced

This can happen if your source file uses tab indenting. The `ghc-mod` helper has its own idea of tab width and reports a specific character range for Vim to highlight. The solution is to either indent with spaces, or adjust your Vim tab width.