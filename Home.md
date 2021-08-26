# How to build ganeti for bullseye with modulus patches

The following guide assumes that you begin with a fresh installation of debian bullseye.

1. Install the following packages:
`sudo apt-get install git build-essential devscripts quilt fakeroot wget`

2. Choose a working directory:
`cd ~/ && mkdir build && cd build`

3. Clone the modulus-sa/ganeti repo:
`git clone https://github.com/modulus-sa/ganeti.git`

4. Change into the ganeti sources directory and switch to the bullseye branch:
`cd ganeti && git checkout bullseye`

5. Create a git tag with a name that starts with 'v3.0', for example:
`git tag -a v3.0.1 -m 'v3.0.1'`

6. Create the debian control file from its template by running:
`debian/rules debian/control`

7. Install required build dependencies:
`sudo apt-get install dh-python pandoc python3-all ghc ghc-ghci cabal-install libghc-case-insensitive-dev libghc-curl-dev libghc-json-dev libghc-snap-server-dev libghc-network-dev libghc-parallel-dev libghc-utf8-string-dev libghc-deepseq-dev libghc-hslogger-dev libghc-cryptonite-dev libghc-text-dev libghc-hinotify-dev libghc-base64-bytestring-dev libghc-zlib-dev libghc-regex-pcre-dev libghc-attoparsec-dev libghc-vector-dev libghc-lifted-base-dev libghc-lens-dev libghc-psqueue-dev libghc-test-framework-quickcheck2-dev libghc-test-framework-hunit-dev libghc-temporary-dev libghc-old-time-dev libpcre3-dev libcurl4-openssl-dev python3-simplejson python3-pyparsing python3-openssl python3-bitarray python3-pyinotify python3-pycurl python3-paramiko python3-sphinx graphviz qemu-utils socat bash-completion`

8. Download current sources from master branch of ganeti/ganeti repo, and save to parent directory as 'ganeti_3.0.1+git20210422.orig.tar.gz'. This step will not work as-is if the master branch deviates from current state of 'bullseye' branch of this repository:
`wget https://github.com/ganeti/ganeti/archive/refs/heads/master.tar.gz -O ../ganeti_3.0.1+git20210422.orig.tar.gz`

9. Run 'git status'. The tree should be clean:
```
~/build/ganeti# git status
On branch bullseye
Your branch is up to date with 'origin/bullseye'.

nothing to commit, working tree clean
```

10. Ensure the source tarball is present in the parent directory with the correct filename:

```
~/build/ganeti# ls ../
ganeti  ganeti_3.0.1+git20210422.orig.tar.gz
```

11. Begin the build process with:
```
~/build/ganeti# debuild -us -uc -sa
```