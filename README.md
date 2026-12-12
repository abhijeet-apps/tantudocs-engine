# tantudocs-engine

LibreOffice core for Android (arm64-v8a), with Writer, Calc and Impress, for TantuDocs.

Run **Actions > Build LibreOffice for Android**. A full build takes several chained runs; the
last one publishes a release with the libraries, assets, Java bindings and sources.

Keep this repository public: it holds only MPL build scripts, and public repositories
do not use up the account's private Actions minutes.

Build recipe adapted from youngengineercompany/psx-office-libreoffice (MPL-2.0), with Calc
kept in and the package name changed.
