*This project has been created as part of the 42 curriculum by rperez-t.*

# push_swap_checker

## Description

The provided `checker` binaries of the push_swap project, with one small program in front
of them that picks the right one for the machine. The subject tells you to check your
`push_swap` with `./checker_OS`, a binary that exists once per operating system on the
intranet. Here the two are kept together, and `checker_OS` is the single name to call, on
Linux and on macOS alike.

| File | What it is |
|---|---|
| `checker_OS` | A `sh` script at the root. Detects the OS and runs the matching binary below |
| `sources/checker_Mac` | The checker for macOS, as downloaded from the intranet |
| `sources/checker_linux` | The checker for Linux, as downloaded from the intranet |

The checker takes the stack `a` as arguments, reads one instruction per line on its
standard input, executes them, and answers `OK` if `a` ends sorted and `b` empty, `KO`
otherwise. Anything wrong (a bad argument, a duplicate, an unknown instruction) is
`Error` on the standard error. It is the reference for the push_swap bonus: yours does
not have to behave exactly like it.

## Instructions

### Requirements

- Linux or macOS on x86-64. Both binaries are x86-64, so on an Apple Silicon Mac the
  system runs it through Rosetta (`softwareupdate --install-rosetta` if it is missing),
  and an ARM Linux cannot run `checker_linux`.
- Nothing to build or install.

### Running

Clone the repository (or copy `checker_OS` and `sources/` together into a folder of your
push_swap: the script looks for the binaries in the `sources/` next to it), and call
`checker_OS` where the subject says `checker_OS`:

```sh
ARG="4 67 3 87 23"
./push_swap $ARG | ./checker_OS $ARG   # OK
```

It also takes instructions typed by hand, one per line, until Ctrl-D:

```sh
printf 'rra\npb\nsa\nrra\npa\n' | ./checker_OS 3 2 1 0   # OK
printf 'sa\nrra\npb\n' | ./checker_OS 3 2 1 0            # KO
./checker_OS 3 2 one 0                                   # Error
```

Arguments, standard input, output and exit status are those of the binary: `checker_OS`
replaces itself with it (`exec`).

To call it from anywhere, link it to a folder of your `PATH`. The link is followed back to
the real files:

```sh
ln -s "$PWD/checker_OS" ~/.local/bin/checker_OS
```

### What `checker_OS` does

1. Finds its own folder, following links, so it works from any directory.
2. `uname -s` says `Darwin` or `Linux`, and that decides between `sources/checker_Mac` and
   `sources/checker_linux`. Any other system stops with a message.
3. Makes the binary executable if it is not: a download or a zip does not keep that.
4. On macOS, removes the `com.apple.quarantine` attribute from `sources/checker_Mac`. A program
   downloaded with a browser carries it, and macOS kills an unsigned one with it
   (`Killed: 9`, status 137) before it can print anything. This is the only thing the
   script changes, and only on files of this folder.
5. Runs the binary with your arguments.

### Testing a push_swap

A quick check of both subject benchmarks, with random lists of distinct numbers:

```sh
for n in 100 500; do
    ARG=$(seq -1000 1000 | sort -R | head -n $n | tr '\n' ' ')
    echo "$n numbers: $(./push_swap $ARG | wc -l) instructions, $(./push_swap $ARG | ./checker_OS $ARG)"
done
```

The subject asks for fewer than 700 instructions for 100 numbers and at most 5500 for 500,
and `OK` each time. Run it several times: one lucky list proves nothing. `sort -R` and
`seq` exist on both macOS and Linux.

### Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `Killed: 9`, or status 137, on macOS | The quarantine attribute. `checker_OS` removes it; if you run `sources/checker_Mac` directly, `xattr -d com.apple.quarantine sources/checker_Mac` |
| `permission denied` on `checker_OS` | `chmod +x checker_OS` |
| `Bad CPU type in executable` on macOS | Rosetta is missing: `softwareupdate --install-rosetta` |
| `exec format error` on Linux | The machine is not x86-64 |
| `checker_OS: unsupported OS` | Only Linux and macOS have a binary |

## Resources

- The push_swap subject, version 10.1, chapter *Bonus part*: where the checker and its
  expected behaviour are described.
- [`man uname`](https://man.archlinux.org/man/uname), [`man xattr`](https://man.archlinux.org/man/xattr) (macOS), [`man 3 exec`](https://man7.org/linux/man-pages/man3/exec.3.html)
- [Gatekeeper and the quarantine attribute](https://support.apple.com/guide/security/gatekeeper-and-runtime-protection-sec5599b66df/web)
