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

## Adding New Features to the Terraform Website
Once you're done adding or modifying features of Terraform, you'll want to add those changes to their website which is housed in this same repository. The easiest way to go about this is to copy pieces from similar providers/resources and only make the changes you need to. More information can be found in [the website subproject](https://github.com/hashicorp/terraform/tree/master/website#terraform-website).

> **NOTE** As noted in their readme, the website uses the Middleman project which is very easy to run locally. You will need Ruby installed to run it - which already should be on your Mac unless you are pre-yosemite (I think). The system Ruby will likely cause a ton of headaches while trying to get this set up...do not mess with it. Just use a package manager such as RVM to install a newer version. The blog post that convinced me of this is [here](https://robots.thoughtbot.com/psa-do-not-use-system-ruby)

### Adding a New Provider
Steps for adding a new provider:   

1. Add a directory for your provider in `terraform/website/source/docs/providers`.
2. Add a directory named `r` under the directory for step 1. This is where the pages for the resources are housed. For example, for a provider named `MyProvider` you should have `terraform/website/source/docs/providers/myprovider/r` at this point.
3. Add a file named `index.html.markdown` in `terraform/website/source/docs/providers/myprovider`. This is the page that will document your provider. It's easiest just to copy one from another provider and make the needed id/content changes.
4. In the `terraform/website/source/assets/stylesheets/_docs.scss` file, add a layout for your provider such as `body.layout-myprovider` to the list. Make sure that whatever comes after the dash matches the `layout:` declaration in the top of the index.html.markdown page you just created.
5. Create a ruby template file in `website/source/layouts` such as `terraform/website/source/layouts/myprovider.erb`. Copy another provider's template file and just make the needed changes.
6. Add an entry to the list of providers in `terraform/website/source/layouts/docs.erb` which points to your provider index page from step 3.

### Adding a New Resource to a Provider   
Steps for adding a new resource:

1. Add a new markdown template file to the `r/` directory for your provider that is named `<resource>.html.markdown`. For example, if I were adding the `github_membership` resource for the Github provider, I would add a file named `membership.html.markdown` to the `terraform/website/source/docs/providers/github/r` directory. It is easiest to copy a similar resource file from another provider and just change the ids/content needed.
2. Add an entry to the resources list in your provider's template file in `terraform/website/source/layouts`. For example, add a list entry to `terraform/website/source/layouts/github.erb` that points to the resource page we created in step 1. If your provider's layout template doesn't have a resources list yet, check out another layout in that directory to see how it's constructed.
