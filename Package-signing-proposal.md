A remaining problem with the distribution of Haskell packages is that
the process from end to end is generally unsecured and lacks any
notion of quality control. This is a problem for a few types of people
who fit into our primary goals:

   1. Community tooling enhancement: General community Haskell users who
   want to be safe and have some measure of quality.
   2. Adoption: Newcomers or possible adopters of Haskell who may
   perceive the lack of an end-to-end security story to be immaturity
   and/or even incompetence.
   3. Commercial use: Businesses (like ourselves) who not only desire to
   be stringent but have requirements from clients from the private
   and public sector that mandate a proper process.

A lot of of good will currently goes into trusting Hackage (1) as a
way of uploading, (2) as an archive, (3) as quality control (none) and
(4) as a download process. None of these are secured to any standard.

This is up for discussion. Previous discussion about this issue has
let to such ideas as:

   - Make Hackage a CA and make Hackage sign packages.
   - Add TLS support to Hackage for upload/download.

In fact, the above approaches are in a process of development, but a
couple years has gone past with no discernible progress. I argue that
this is good; these solutions (as is) are not a good idea because:

   1. We do not want to have to trust Hackage. If Hackage is compromised,
   its signatures are worthless. A false sense of security is more
   harmful than a keen awareness of no security.
   2. TLS support is always good. But implementing it solo would make
   many users feel that the entire problem is now solved. We’ve got
   TLS, surely they must have it under control. This would be a case
   of a poor solution preventing further interest in a good solution.
   3. I’ve seen more than enough worrying discussion about using X and Y
   crypto library to implement such and such cryptographic function
   which *we should not be doing.* It is both a waste of effort and a
   violation of the golden rule: do not implement security software
   yourself.

It seems much more safe and practical to go with package
signing. Michael and I have discussed the following solution of
“reviewing”. Hopefully it will be entirely unsurprising and
obvious. It goes roughly like this:

   1. When an author creates a package, they make a review of the package
   which consists of some claim about the state of the package and a
   public-key signature of the .tar.gz. of that package. (Probably
   both should be signed together.)
   2. The author uploads this review to a separate archive, decoupled
   from the package, such as to a specially made web service or simply
   to a Github repository of package signatures.
   3. When a user of a package downloads this package or comes to use it
   in some way, they first acquire that author’s public key from a key
   server, and then use the appropriate signature verification
   software to check the package.

The nature of a signature depends on the review and the reviewer; this
is why I use the term “review” and not simply signing:

   - As an author, I sign that I wrote the package and I am a trustworthy
   author.
   - As an interested user or collaborator who reviews the diff of each
   new release, I verify that, indeed, the package is of a particular
   standard of quality.
   - As an automated process like Stackage or Nix, I verify that this
   package builds (for a given package set) and passes test suites, but
   make no comment on its security.
   - As a business, I might perform an audit on a package to verify that
   it is up to a certain standard of quality.

Within this process the following points hold:

   - Any subsequent releases of the package by the author should be
   reviewed (signed) again. Fortunately, reviews of updates can be much
   easier than an initial audit.
   - In fact, not just the author, but anyone can review a package and
   upload their signature to the signature archive.
   - The signature archive itself does not have to be secure. There can
   be any number of mirrors.
   - The package archive (e.g. Hackage, Stackage or a mirror) does not
   have to be secure.
   - The transport layer from end-to-end of the packages does not have to
   be secure.
   - The ability for anyone to sign a release and state the kind of
   signature they’re giving means that one doesn’t necessarily have to
   just trust the author, but can rely on other/additional reviews.

Note: we’re not talking about source control here, signing Git commits
or tags is a misleading notion. We are specifically referring to
signing the .tar.gz archive itself.

To implement this solution, the software already exists:

   - PGP and GnuPG come with signing, verification and a notion of web of
   trust out of the box.
   - Key servers for storing and discovery already exist,
   e.g. keys.gnupg.net, keyserver.ubuntu.com, pgp.mit.edu, etc.

What, I believe, we would need to implement this, would be:

   - Some very clear education to users on the signing process; how to
   acquire and verify people’s keys and build a web of trust, etc.
   - Perhaps a small bit of tooling to sign a package that would just
   call PGP and the signature to our TBD review server(s).
   - Any support necessary to ensure that this process is as smooth on
   Windows and OS X as it is on Linux.
   - Possibly a web site to host reviews.

What Github and Git teach us is that if you make the steps as simple
as git init; git remote add …; git push; then any developer will
happily follow this process. Make it hard and nobody will do it.

Some example work in this area from 2013:
https://github.com/chrisdone/cabal-sign This serves as a
demonstration, but it couples the signature with the package. I don’t
recommend this software or propose it, but the README is rather
illustrative of how simple the process can be. To be clear, use of
standard key servers with education on how to maintain a web of trust
would be the preferred approach here.

Also: http://central.sonatype.org/pages/ossrh-guide.html 

Debian’s package manager:
http://manpages.ubuntu.com/manpages/gutsy/man1/dpkg-sig.1.html