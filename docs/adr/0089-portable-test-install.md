# 0089 Portable installation of unsigned test packages

Use the distribution CLI to copy the verified stage of a complete local package
into a new operator-selected directory on the matching target OS. Require the
controlled-test acknowledgement and independent build labels. Reconstruct the
expected archive for comparison and copy the verified in-memory payload without
extracting archive entries.

The existing filesystem grant provides exclusive directory and file creation.
Its rename has no no-replace contract. Create the destination directly and
report success only after checking the installed inventory, bytes and Linux
modes. An interruption can leave an incomplete directory. Leave it in place and
require a different destination on retry.

Require absolute paths and check each existing directory component for links.
Use a private, stable local namespace controlled by the operator. The
path-based grant cannot pin ancestor directories against concurrent replacement
or establish Windows ACLs. No activation or system integration occurs.
