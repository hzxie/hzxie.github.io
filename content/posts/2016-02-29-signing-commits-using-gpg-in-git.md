---
title: Signing commits using GPG in Git
slug: signing-commits-using-gpg-in-git
author: Haozhe Xie
type: post
date: 2016-02-29T14:06:31+00:00
readingTime: 3
featureImg: /2016/02/git-gpg-thumbnail.webp
categories:
  - DevOps
tags:
  - Git
---

Git is cryptographically secure, but it's not foolproof. If you take work from others on the internet and want to verify that commits are actually from a trusted source, Git can sign and verify work with GPG.

### Generate a GPG Key

To sign anything, you first need GPG installed and a personal key. Check whether you already have one:

```bash
gpg --list-keys
```

```plain
/home/hzxie/.gnupg/pubring.gpg
------------------------------
pub   4096R/3DBF9592 2016-02-15
uid                  Haozhe Xie (GPG key for GitHub) <noreply@haozhexie.com>
sub   4096R/BFEB9969 2016-02-15
```

If the list is empty, generate a key. On GPG 2.1 and later, `--full-generate-key` lets you choose the algorithm and a 4096-bit RSA key, which GitHub recommends:

```bash
gpg --full-generate-key   # "gpg --gen-key" on older versions
```

### Tell Git to Sign with Your Key

Copy the ID of the key you want to use (here it is `3DBF9592`) and point Git at it:

```bash
git config --global user.signingkey 3DBF9592
git config --global commit.gpgsign true   # sign every commit automatically
```

With `commit.gpgsign` enabled, Git signs your commits by default. You can also sign on demand with `git commit -S`, and sign a tag with `git tag -s`.

### Add the Key to GitHub

Export the public key in ASCII-armored form:

```bash
gpg --armor --export 3DBF9592
```

Copy everything from `-----BEGIN PGP PUBLIC KEY BLOCK-----` to `-----END PGP PUBLIC KEY BLOCK-----`, then paste it into your [GitHub GPG keys settings](https://github.com/settings/keys).

![GitHub GPG settings](/2016/03/GitHub-GPG-Settings.webp)

### Verify the Signature

After committing, check the signature locally:

```bash
git log --show-signature -1
```

Once the key is on your account, GitHub shows a green **Verified** badge next to every commit and tag whose signature it can match.

### References

  * [Git Tools - Signing Your Work (Pro Git)](https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work)
  * [Generating a new GPG key (GitHub Docs)](https://docs.github.com/en/authentication/managing-commit-signature-verification/generating-a-new-gpg-key)
