# Development Log — 2026-11-29

This log records the move of the existing Clojure practice workflow to Ubuntu and the environment checks completed on this date. The existing learning source and project configuration were retained.

## Environment

| Component | Verified version or state | Verification |
| --- | --- | --- |
| Laptop and OS | Dell Latitude 5420; Ubuntu 26.04.1 LTS, 64-bit | DMI product name and `/etc/os-release` |
| Visual Studio Code | 1.148.0 | `code --version` |
| Git | 2.53.0 | `git --version` |
| GitHub CLI | 2.46.0 | `gh --version` |
| OpenJDK | 21.0.13.1 | `java -version` |
| `JAVA_HOME` | Export configured in `~/.bashrc` as `/usr/lib/jvm/java-21-openjdk-amd64` | Read-only inspection of the shell startup file |
| `rlwrap` | 0.47 | `rlwrap --version` |
| Clojure CLI | 1.12.7.1681 | `clojure --version`, `clj --version` |
| Calva | 2.0.613 | VS Code extension inventory |

Git's configured author identity was checked. The Git remote points to `sandeshkhatribct35/clojure-practice`.

## Setup and migration

- Installed Ubuntu on the Dell Latitude 5420 and moved the existing project workflow from Windows to Ubuntu.
- Installed Git and configured the Git author identity.
- Installed VS Code and verified its version.
- Installed OpenJDK 21 and configured `JAVA_HOME` in `~/.bashrc`.
- Installed `rlwrap`, which is a prerequisite for the official Linux Clojure CLI installation and improves command-line interaction with `clj`.
- Downloaded the official Clojure Linux installer to `/tmp`, inspected it, then ran it with administrator privileges from `/tmp`. The script installed the CLI under `/usr/local`; it downloads a pinned tools archive and checks its SHA-256 checksum before installation.
- Installed Calva from the VS Code Marketplace and verified version 2.0.613. VS Code initially installed the optional Calva Spritz extension from Calva's extension pack; it was removed, and the extension inventory showed Calva as the requested installed extension.
- Kept `deps.edn` as `{:paths ["src"]}` and did not alter the learning source during environment setup.

## Project execution and verification

The project has no `-main` function. Its source file contains top-level forms and ends with interactive input, so it was run by loading the file through the Clojure CLI from the project directory:

```bash
clojure -M -e '(load-file "src/clojure_practice/core.clj")'
```

Sample input was supplied for the name and tuition fee prompts. The file completed, and a fee input of NPR 3000 produced an updated fee of NPR 3500. The terminal REPL was also started and evaluated `(+ 1 2)`, returning `3`.

The Clojure runtime artifact was present in the local Maven cache after CLI execution. The project itself does not declare additional application dependencies in `deps.edn`.

## Challenges and solutions

- **System installation needed administrator authentication.** The package and CLI installation commands required an interactive `sudo` session. The commands were completed from Ubuntu with the user's local authentication; no password was recorded in the repository.
- **The CLI installer was a downloaded shell script.** It was saved in `/tmp` and inspected before execution. Running it from `/tmp` kept its temporary archive files outside the project; its own SHA-256 check validates the pinned tools archive.
- **The source file reads from standard input.** Loading it as an editor evaluation is not a reliable way to answer `read-line` prompts. Running it from a terminal with the Clojure CLI allows interactive input.
- **`JAVA_HOME` differs by shell context.** The export exists in `~/.bashrc`; a non-interactive command shell may not load that file. Check `echo "$JAVA_HOME"` in a new interactive terminal.
- **GitHub CLI authentication needs a fresh check.** Authentication was reported as successful after setup, but the current `gh auth status` command reports the saved sign-in as invalid. No credentials were displayed. Reauthenticate before relying on authenticated `gh` operations.

## GitHub and documentation

The existing repository remote was retained. On 2026-11-29, the live `master` branch was checked with `git ls-remote`; it pointed to commit `ccdc765` (`docs: refresh Clojure project guide`). The working branch and its `origin/master` tracking reference were synchronized at the time of the audit.

Project documentation was updated to explain the Clojure learning project, the Ubuntu toolchain, the run command, the Calva workflow, and the roadmap. No Clojure learning topics are claimed as newly studied on this setup date.

## Lessons learned

- A Java runtime is not enough for Java development; the JDK supplies the compiler and tools needed by JVM projects.
- The Clojure CLI uses `deps.edn` to build a project classpath and launch forms; a project can run without defining `-main` when its code is loaded directly.
- The REPL is useful for immediate feedback, while full-file programs that call `read-line` should be run with an interactive standard input.
- Check installed tool versions and the actual GitHub authentication status instead of assuming setup succeeded from the presence of a command-line tool.
