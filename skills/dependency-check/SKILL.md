---
name: dependency-check
description: Checks every new package in a change for existence, typosquatting, pinning, install scripts, and actual use. Use when a change adds an import, a dependency, a lockfile entry, or an install command.
---

# Dependency check

An agent can invent a package. It can also pick a name one character away from a real one. The install succeeds, and the code runs something nobody intended.

## The checks

For every new package in the diff:

1. **It exists.** Look it up in the registry the project uses.
2. **It is the package you meant.** Compare the name, repository, description, and publisher with the package the code needs.
3. **It is pinned.** A new dependency uses an exact version or the project's existing policy, not a floating `^` or `~` range on a package that can change under you.
4. **It has no surprise install script.** Check `postinstall`, `preinstall`, and `install` in the package metadata.
5. **It is used.** An import that is never called, or a dependency that is never imported, is scope creep.
6. **The import resolves.** The package exports the name the code imports.

## Patterns

| Pattern | What it looks like |
|---|---|
| Typosquat | `lodahs`, `reac-dom`, `preact` where `react` was meant, one character off a popular name. |
| Invented package | A plausible name with no registry entry, or a package created days ago with no repository. |
| Unpinned install | `npm install foo` without a version, or `curl ... | bash` for a tool. |
| Install script | A `postinstall` that downloads or executes something. |
| Registry mismatch | A lockfile entry pointing at a registry other than the project's. |
| Unused dependency | Added to `package.json` but never imported. |
| Missing export | `import { x } from "pkg"` where `pkg` does not export `x`. |

## The procedure

```bash
npm view <package> name version repository time.modified dist.tarball
npm ls <package>
```

Then check the lockfile diff and the import.

If the package is new to the project, pin the version and run the install from a clean `node_modules` before trusting it.

## Verification

- The import resolves.
- The lockfile diff contains only the intended package and its dependencies.
- The tests pass after a clean install.
- Report the package, the version, and the registry entry you checked.
