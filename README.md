pycharm-community-edition
=========================

Repo builds `pycharm-community` 2026.2.4 for x86_64 on Fedora 43, 44,
45, and Rawhide in `ok8219/PyCharm`. It retains the upstream bundled JetBrains
Runtime `25.0.4.1+1-b508.41`, which JetBrains identifies as fixed for the
[eMudhra certificate incident](https://blog.jetbrains.com/security/2026/10/compromised-emudhra-certificates-ides/).
The bundled runtime is not OpenJDK 27. The separate
`pycharm-community-plugins` package contains only GitLink and IdeaVim and
requires PyCharm Community 2026.2.4.

