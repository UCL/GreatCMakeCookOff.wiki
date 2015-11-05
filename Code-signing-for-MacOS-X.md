Security nerds, avert your eyes.

1. create a *code-signing* certificate:
    - open key-chain access
    - select the login keychain (top-left panel)
    - menu KeyChain Access/Certificate Assistant/Create a certificate
    - choose a certificate name, self-signed, code-signing
    - curse Apple for not providing a command-line utility
1. run cmake with:

    ~~~bash
    cmake -DCERTIFICATE="certificate name" .
    ~~~

1. to every mpi target, add in the relevant CMakeLists.txt:

    ~~~CMake
    add_codesigning(targetname)
    ~~~

1. the very first time the certificate is used (during build) click always allow
