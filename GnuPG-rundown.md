### Generate a private key

    gpg --gen-key

Note the ID of the key you generated.

List keys in your keyring

    gpg --list-keys

Export your public key for others to see.

    gpg --export --armor key-id

### Import someone else's key

Copy the key contents into a file

    gpg --import filename

Sign someone else's key

    gpg --sign-key email-address

Set a trust level on someone else's key (for web of trust)

    gpg --edit-key email-address
    gpg> trust

Should probably choose 3.

### Create & verify signatures

Create a signature

    gpg --detach-sign --armor filename

Verify a signature

    gpg --verify filename.asc