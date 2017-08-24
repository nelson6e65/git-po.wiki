Welcome to the git-po wiki!

# Build Git
## Installing dependencies 

**Minimal dependencies**

```sh
sudo dnf install dh-autoreconf curl-devel expat-devel gettext-devel openssl-devel perl-devel zlib-devel
```

or

```sh
sudo apt-get install dh-autoreconf libcurl4-gnutls-dev libexpat1-dev gettext libz-dev libssl-dev
```

**Optional dependencies:**


```sh
sudo dnf install asciidoc xmlto docbook2X getopt
```
> Addtionally, due to binary name differences: `sudo ln -s /usr/bin/db2x_docbook2texi /usr/bin/docbook2x-texi`

or

```sh
sudo apt-get install asciidoc xmlto docbook2x getopt
```


> **Note**: For further info, check _**"Installing from sources"**_ in https://git-scm.com/book/en/v2/Getting-Started-Installing-Git