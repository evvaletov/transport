# TRANSPORT credits and provenance

## Acknowledgements

Urs Rohrer developed the PSI framework. K. L. Brown, D. C. Carey, Ch. Iselin and F. Rothacker wrote the earlier CERN, SLAC and Fermilab version (CERN 80-04).

In the [original PSI notice](https://web.archive.org/web/20250218102604id_/https://aea.web.psi.ch/Urs_Rohrer/MyWeb/trans.htm), Rohrer asks authors who publish results in reports or journals to use this citation.

> PSI Graphic Transport Framework by U. Rohrer based on a CERN-SLAC-FERMILAB version by K.L. Brown et al.

Citing the original PSI version alone is sufficient. My contribution is to make TRANSPORT build and run on modern Windows and Linux. A brief acknowledgement of my build is welcome but optional.

## This port

Eremey Valetov adapted the PSI solver for 64-bit Windows and Linux. The port includes a command-line interface, an optional editor and an offline HTML report. It builds on the [PSI Fortran source](https://github.com/cenit/Transport/blob/65a563237051954e4164a7d5d90eb69e14571a63/linux-macOS/Transport/sources/translin.f) preserved in the cenit/Transport mirror. The [PSI readme](https://github.com/cenit/Transport/blob/65a563237051954e4164a7d5d90eb69e14571a63/linux-macOS/Transport/README.md) identifies the earlier authors. David C. Carey rewrote TRANSPORT at Fermilab in 1971 and 1972. Urs Rohrer later extended it at SIN and PSI.

Both executables derive from the Linux Fortran source and run without the original graphical framework. The version number `1.0.0` identifies this independent port. The repository contains documentation only. Each release archive contains the executable, examples and editor.

## Components

GCC and GNU Fortran produced the Linux build, which uses the system runtime libraries. The Windows cross-build used f2c, Netlib libf2c and MinGW-w64 on Linux. Its only imported DLLs are `KERNEL32.dll` and `msvcrt.dll`. Each archive includes the relevant notices in `NOTICES`. Those terms apply to the respective components.

PSI and Rohrer give no guarantee of the accuracy or usefulness of the results. Use trusted input files and check the units, fit diagnostics and results independently.
