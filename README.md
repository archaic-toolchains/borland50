# Borland C++ 5.0 (Win32)

The command-line compiler from the Borland C++ Development Suite 5.0 R1 CD, released March 26, 1996. `BCC32.EXE` emits 32-bit OMF objects.

## Source and provenance

- [Original CD image](https://archive.org/details/bcd50r1), file `bcd50r1.iso`
- CD SHA-256 `f73d9ab93ecdeeb5a1c53e4a60c932cea7ec53f99e1f975ef60eac576a0045dc`
- `BC5/BIN/BCC32.EXE` SHA-256 `30740914bef525244166b5920cb404f27b3f7ef875c091f1088d8b47ac491ee5`

Borland owns the original compiler. This repository records the source pin and extraction procedure.

## Extract and compile

From a directory containing the CD image, run:

```sh
sha256sum -c <<'SUMS'
f73d9ab93ecdeeb5a1c53e4a60c932cea7ec53f99e1f975ef60eac576a0045dc  bcd50r1.iso
SUMS
mkdir -p BC5
bsdtar -xf bcd50r1.iso -C BC5 --strip-components 1 BC5/BIN BC5/INCLUDE BC5/LIB
```

With the extracted tree at `C:\BC5`, compile from a Windows command prompt:

```bat
C:\BC5\BIN\BCC32.EXE -IC:\BC5\INCLUDE -LC:\BC5\LIB -c example.c
```
