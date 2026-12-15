# Getting Started

This tutorial uses a small C++ Hello World program to show how GitHub features
work together. You can follow the steps in your browser, or build and test the
working example on your computer.

## Follow the tutorial in your browser

1. Open the [tutorial repository](https://github.com/aviborg/github-tutorial).
2. Read the [walkthrough](https://github.com/aviborg/github-tutorial/blob/main/docs/00-walkthrough.md).
3. Follow the chapters in the
   [tutorial guide](https://github.com/aviborg/github-tutorial/blob/main/docs/index.md).

The walkthrough starts with creating a repository, adding `hello.cpp`, and
setting up a GitHub Actions workflow. You can use your own repository to try
the steps.

## Build and test the example locally

You need Git, a C++ compiler such as `g++`, and Bash. Run:

```bash
git clone https://github.com/aviborg/github-tutorial.git
cd github-tutorial
g++ hello.cpp -o hello
bash tests/test.sh ./hello
```

The test prints `OK` when the program outputs `Hello World!`.

## Explore the workflows

Open the repository's **Actions** tab to see the workflows build and test the
program. The [Build and test chapter](https://github.com/aviborg/github-tutorial/blob/main/docs/03-build-test.md)
explains how those workflows work.
