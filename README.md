# TRANSPORT for Windows and Linux

TRANSPORT calculates beam optics and fits beamline parameters. This independent port of the PSI solver runs on 64-bit Windows and Linux.

**I provide these TRANSPORT builds for their historical value.** For production use, I recommend [COSY INFINITY](https://www.bmtdynamics.org/cosy/) or another modern beam optics code.

## Run an example

Extract the archive to a writable location. From the `transport` folder, try the triplet, one of seven examples.

* [Windows x64 (ZIP)](https://github.com/evvaletov/transport/releases/download/v1.0-local/TRANSPORT-1.0-local-windows-x64.zip). In PowerShell, run `.\trans.exe examples\TRIPLET.DAT`.
* [Linux x86-64 (tar.gz)](https://github.com/evvaletov/transport/releases/download/v1.0-local/TRANSPORT-1.0-local-linux-x86_64.tar.gz). In a terminal, run `./trans examples/TRIPLET.DAT`.

Open `RUN0001/RUN.HTM` to see the beam envelopes and input deck offline. Each run has its own folder with a listing (`FOR002.DAT`), status (`STATUS.TXT`) and CSV files. Use trusted inputs and check units and fit diagnostics.

Linux needs glibc 2.34 or later (including libm.so.6), libgfortran.so.5 and libgcc_s.so.1. The Windows build passed 24 tests under Wine 11 on Linux. Native Windows testing is pending.

Only the optional `Transport.pyw` editor needs Python 3.9 or later with Tk. To launch it, use `python3 Transport.pyw` on Linux or `py -3 Transport.pyw` on Windows with the Python launcher installed.

## Builds

I built both executables on Linux, using GCC and GNU Fortran for Linux and f2c and MinGW-w64 for Windows. This repository contains documentation only. Each [release](https://github.com/evvaletov/transport/releases) provides the two binary archives and [SHA-256 checksums](https://github.com/evvaletov/transport/releases/download/v1.0-local/SHA256SUMS). See [credits and provenance](CREDITS.md).

## COSY INFINITY benchmarks

* R. Hipple and M. Berz, [Implementation of Benchmarks for Precision Tracking in Storage Rings](https://proceedings.jacow.org/ICAP2015/papers/modbc3.pdf), ICAP 2015, paper MODBC3. The authors compare tracking in a magnetic dipole with the analytic orbit and with Runge-Kutta integration.
* E. Valetov, M. Berz and K. Makino, [Validation of transfer map calculation for electrostatic deflectors in the code COSY INFINITY](https://doi.org/10.1142/S0217751X19420107), *International Journal of Modern Physics A* **34**, 1942010 (2019). The [technical report](https://arxiv.org/abs/1802.06074) includes test cases and code for spherical and cylindrical deflectors.

## Acknowledgements

Urs Rohrer developed the PSI framework. K. L. Brown, D. C. Carey, Ch. Iselin and F. Rothacker wrote the earlier CERN, SLAC and Fermilab version (CERN 80-04).

In the [original PSI notice](https://web.archive.org/web/20250218102604id_/https://aea.web.psi.ch/Urs_Rohrer/MyWeb/trans.htm), Rohrer asks authors who publish results in reports or journals to use this citation.

> PSI Graphic Transport Framework by U. Rohrer based on a CERN-SLAC-FERMILAB version by K.L. Brown et al.

Citing the original PSI version alone is sufficient. My contribution is to make TRANSPORT build and run on modern Windows and Linux. A brief acknowledgement of my build is welcome but optional.
