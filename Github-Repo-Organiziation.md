# Github Repo Organization

This page explains the rationale behind the github repo organizational structure.

## Directory Structure Overview

The github repository has the following general organizational structure.  The structure has been simplified for clarity:
```
├── docker
│   ├── baseos
│   |   ├── centos
│   |   │   └── develop
│   |   │       ├── Dockerfile
│   |   │       └── hooks
│   |   │           └── post_push
│   |   └── gcc
│           └── gcc550
│               ├── Dockerfile
│               └── hooks
│                   └── post_push
|
└── README.md
```

- `hooks`: the hooks directory is included as a subdirectory to each specific baseos folder and contains the `post_push` instructions that dockerhub uses to determine how to autobuild and tag a given Dockerfile