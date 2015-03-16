Windows download: https://www.gnupg.org/download/

Start the agent daemon:

    chris@retina:~$ wine "C:\Program Files (x86)\GNU\GnuPG\bin\gpg-agent.exe" --daemon
    gpg-agent[8]: gpg-agent (GnuPG) 2.1.1 started

### Generating

Prompts for your details just like on Linux:

    chris@retina:~$ wine "C:\Program Files (x86)\GNU\GnuPG\bin\gpg.exe" --gen-key
    gpg (GnuPG) 2.1.1; Copyright (C) 2014 Free Software Foundation, Inc.
    This is free software: you are free to change and redistribute it.
    There is NO WARRANTY, to the extent permitted by law.

    Note: Use "gpg --full-gen-key" for a full featured key generation dialog.

    GnuPG needs to construct a user ID to identify your key.

    Real name:

### Signing

Signing process:

    wine "C:\Program Files (x86)\GNU\GnuPG\bin\gpg.exe" --sign x.txt

Prompts for a password.

Outputs signature:

    chris@retina:~$ ls x.*
    x.txt x.txt.gpg

