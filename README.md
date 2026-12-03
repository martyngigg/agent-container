# Agent container

A basic container for running [Pi](https://docs.pi.dev).

The startup script does not mount any host directories by default. There is
an option (`-w`) to mount the current working directory but this will be
refused if the current working directory is `$HOME`.
