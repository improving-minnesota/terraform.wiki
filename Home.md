Getting started with developing for Terraform:

1. Install Go
1. Get Terraform source
1. Add OPI remote


## Installing Go

Install the Golang toolkit using Homebrew (Ensure you have at minimum Go 1.5.1)

```bash
$ brew update && brew install go
```

The easiest way to develop Go code is to define a `$GOPATH` environment variable. All Go code will be checked out to this file path. (e.g. `export GOPATH=~/workspace/go`).

When Go checks out dependent libraries (using `go get ...`), they will be cloned to `$GOPATH/src`.

Define $GOPATH and add it to your shell rc script so it is always defined.

## Get the Terraform source

Use Go's dependency management capabilities to get the upstream Terraform source:

```bash
$ go get -d github.com/hashicorp/terraform
```

The `-d` flag tells Go to just download the source and not try to compile anything.
After running this, the Terraform code will be in `$GOPATH/src/github.com/hashicorp/terraform`.
Switch to this directory and it should be a fully cloned Git repository.

## Add the OPI Github remote

```bash
$ cd $GOPATH/src/github.com/hashicorp/terraform
$ git remote add opi git@github.com:objectpartners/terraform.git
```

## Building/Testing Terraform

The Terraform maintainers have added extensive documenting regarding contributions to Terraform and how to develop it: https://github.com/hashicorp/terraform/blob/master/CONTRIBUTING.md
