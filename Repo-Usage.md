# Branches

## master

Should contain whatever is currently 'in production'.

## milestone-* branches

Serve as develop/staging branches, i.e. for wholesome testing of the integrated features, before being merged into master.

Both **milestone** and **master** branches require 2 reviews be done before a pull request can proceed.

## feat-* branches

Please have the names of your feature branches start with the 'feat-' prefix, followed by a short description of what the given feature is, for ease of orientation. Operate however you wish inside feature branches, but make sure that whenever you issue a pull request, the code is documented, works, and is generally something you deem production-ready.

## Mode of operation

Do not issue pull requests directly to master, instead, choose the relevant 'milestone-*' branch. Master always originates from these.