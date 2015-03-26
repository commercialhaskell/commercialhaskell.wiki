This document describes how to conduct an informal key signing party with a small group of individuals.

### Meet with your participants

Make a phone call, hangout, meet in person, etc.

### Export your keys and transfer by key server or email

    gpg --list-keys
    gpg --export --armor key-id

The resulting output can be sent by email in plain text. We're going to verify in the party.

### Import the other person's key

    gpg --import filename

### Read out the fingerprint

Run `gpg --list-keys` to see a list of keys. Then run

    gpg --fingerprint the-id

to see the fingerprint of that person's key.

It might look like this:

    $ gpg --list-keys
    /home/chris/.gnupg/pubring.gpg
    ------------------------------
    pub   2048R/1236D555 2015-02-26
    uid                  Dave Jones <dave@example.com>
    sub   2048R/12341234 2015-02-26

    $ gpg --fingerprint 1236D555
    pub   2048R/1236D555 2015-02-26
          Key fingerprint = ADD9 PB09 887P BE32 3KF9  F701 2141 7080 9616 E227
    uid                  Dave Jones <dave@example.com>
    sub   2048R/12341234 2015-02-26

One of you read it out and have the other confirm that you have the same fingerprint.

### Sign their key after verifying the fingerprint

    gpg --sign-key email-address

### Trust the key

Mark the key as trusted marginally:

    gpg --edit-key email-address
    gpg> trust
    3

### Optional: test signing/verifying

You can check everything by having them sign a file like this:

    gpg --detach-sign --armor filename

They send you the signature over a plaintext email and you verify it securely like this:

    gpg --verify filename.asc
