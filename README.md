# Getting Started with SONiC

![Build Pipeline](https://img.shields.io/github/actions/workflow/status/r12f/sonic-book/mdbook.yml)

Version: [English](https://r12f.com/sonic-book/en/) | [Chinese, WIP](https://r12f.com/sonic-book/cn/)

> What is SONiC?
> 
> Software for Open Networking in the Cloud (SONiC) is an open source network operating system (NOS) based on Linux that runs on switches from multiple vendors and ASICs. SONiC offers a full suite of network functionality, like BGP and RDMA, that has been production-hardened in the data centers of some of the largest cloud service providers. It offers teams the flexibility to create the network solutions they need while leveraging the collective strength of a large ecosystem and community.
> 
> -- from [SONiC Foundation](https://sonicfoundation.dev/)

You might be interested in SONiC because it's powerful enough to suit your needs, because its use in Azure makes it practical and promising, or because its architecture is flexible and easy to extend. However, you may find yourself lost in the sea of documentation and code — either because the documentation is too high-level and not hands-on, or because it goes deep into specific features such as High Level Design documents. You may be wondering where and how to start.

If so, this book is for you.

"Getting Started with SONiC" is a book intended to help people get started with [SONiC](https://sonicfoundation.dev/). It contains tutorials that guide you through building a SONiC image, deploying it on hardware or virtually, and performing basic network operations to gain hands-on experience. The book also introduces the high-level architecture, codebase, and typical workflows to help you understand the internals and begin development.

If you find this book useful, please star the repository or contribute by submitting PRs for content, bug fixes, or translations.

## How to build

### Prerequisites

1. Install `just` by following the [installation guide](https://github.com/casey/just#installation). We use `just` instead of `make` because it is easier to manage and use.
2. Install PowerShell by following the [installation guide](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-linux?view=powershell-7.3). We use PowerShell as our scripting engine so the build can run on any platform.
3. Run `just init` to install mdBook and related plugins. This is a one-time initialization step.

### Build

Run `just build` to build the book. The output will be in the `book/` folder.

### Serve

Run `just serve` to serve the book locally. You can then visit `http://localhost:3000` to view the book.

If you need to serve the book in a specific translation, run `just po-serve <lang>`. For example, `just po-serve en` will serve the book in English.

## Acknowledgements

Huge thanks to the following contributors; without you, this book would not exist!

[@bingwang-ms](https://github.com/bingwang-ms)

## License

This book is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
