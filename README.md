How Nix works, why it runs on almost every Linux distribution and macOS

The most important thing to understand is this:

Nix is not a Linux distribution, and it is not a traditional package manager. It is a system for building, storing, and managing software in a reproducible and isolated way.

That's why you can install Nix on Ubuntu, Debian, Arch, Fedora, NixOS, and macOS without replacing the operating system.

To really understand why, we need to look at how traditional package managers work, what Nix does differently, and how its architecture makes it portable.

1. First, understand the problem Nix solves

Imagine you install Python on Ubuntu:

bash

sudo apt install python3

Your package manager typically installs files into locations such as:

text

/usr/bin/python3
/usr/lib/python3/
/usr/share/
/etc/

Now imagine installing another application that requires a different version of Python or a different version of a library.

You can run into problems:

- Two applications require incompatible versions of the same library.
- Updating a library breaks an application that depended on its previous version.
- Removing a package accidentally affects other software.
- Your development environment differs from the environment on another machine.
- Reproducing an old software build becomes difficult.

Traditional package managers generally manage software at the operating-system level.

Nix takes a fundamentally different approach.

Instead of installing software into shared system directories, Nix stores software in isolated, version-specific directories.

These directories live inside:

text

/nix/store/

For example:

text

/nix/store/
├── abc123-python-3.12.8/
├── def456-python-3.11.11/
├── ghi789-openssl-3.4.0/
├── jkl012-openssl-3.3.2/
└── mno345-nodejs-22.12.0/

The strings at the beginning are illustrative store hashes.

Notice something important:

You can have Python 3.11 and Python 3.12 installed simultaneously.

You can also have multiple versions of OpenSSL.

They don't overwrite each other because they occupy different directories.

This is the foundation of Nix.

2. What exactly is /nix/store?

Think of /nix/store as a database of software installations.

Every package is stored in its own directory, and the directory name identifies a particular build.

For example:

text

/nix/store/abc123-python-3.12.8/

Might contain:

text

bin/
  python3

lib/
  libpython3.12.so

include/
  python3.12/

share/
  doc/

The key idea is that Nix does not normally modify an existing package installation when installing another package.

Instead, it creates another store path.

This gives you several benefits:

- Different versions can coexist.
- Existing applications don't unexpectedly change when another package is installed.
- Software can be shared between users.
- Old versions can remain available for rollback.
- Dependencies can be precisely identified.

There is another interesting detail:

Nix store paths are immutable by design.

Once a package has been built and placed in the store, Nix treats it as read-only.

That means applications aren't supposed to modify their own installed files.

If you need a different version or configuration, Nix creates a different store path.

This is one of the reasons Nix is so powerful.

3. How does Nix know which packages to install?

This is where the Nix language and the Nix package manager come into play.

They are related, but they are not the same thing.

There are three important concepts:

Component | Purpose
Nix language | Describes packages, configurations, and dependencies
Nix package manager | Evaluates expressions and manages builds and installations
Nixpkgs | A massive collection of package definitions

For example, consider this Nix expression:

nix

{
  pkgs ? import <nixpkgs> {}
}:

pkgs.hello

This expression says:

1. Import the Nixpkgs package collection.
2. Find the package called hello.
3. Return its package definition.

Nixpkgs contains definitions for thousands of applications and libraries.

These definitions describe things such as:

- Where the source code comes from.
- Which version to download.
- Which dependencies are required.
- How to compile the software.
- How to install the resulting files.
- Which build options to enable.

A package definition is essentially a recipe for producing software.

It is not necessarily the software itself.

This distinction is crucial.

4. The most important concept: derivations

A derivation is Nix's description of how to build something.

Let's say you want to install Git.

Nix doesn't simply say:

Download Git and put it somewhere.

It creates a build description containing information such as:

text

Package: git

Version: 2.x

Source:
  Git source code

Build dependencies:
  gcc
  make
  openssl
  curl
  zlib

Build instructions:
  Configure
  Compile
  Install

Environment:
  Specific compiler
  Specific library paths
  Specific build variables

This build description is called a derivation.

You can think of it as a function:

\text{Git package} =
f(\text{source},\text{compiler},\text{dependencies},\text{build instructions})

The inputs determine the build result.

For example:

text

Git
 ├── GCC
 ├── OpenSSL
 ├── curl
 │    └── zlib
 └── Perl

Nix understands this dependency graph.

It knows which dependencies must exist before Git can be built.

It can then build them in the correct order.

How a package actually gets installed

The process looks approximately like this:

1. Nix expression

You describe the package you want.

2. Evaluation

Nix evaluates the expression and resolves dependencies.

3. Derivation (.drv)

Nix creates a concrete build recipe.

4. Realisation

Nix downloads an existing build or builds it locally.

5. Nix store

The resulting package is placed in /nix/store.

6. Profile

The package becomes available in your environment.

An important optimization: Nix doesn't necessarily compile everything itself.

If someone has already built the exact required package and uploaded it to a binary cache, Nix can download that result instead.

For example, the official NixOS cache contains prebuilt packages.

This is why installing large applications can sometimes be surprisingly fast.

5. How does Nix prevent dependency conflicts?

Let's use a practical example.

Imagine you have two applications:

text

Application A
  Requires OpenSSL 3.0

Application B
  Requires OpenSSL 3.4

On a conventional system, both applications might expect OpenSSL in a shared system location.

This can cause compatibility problems.

Nix instead produces something conceptually like:

text

/nix/store/
├── aaa-openssl-3.0/
├── bbb-openssl-3.4/
├── ccc-application-a/
└── ddd-application-b/

Application A is built with references to its OpenSSL 3.0 dependency.

Application B is built with references to its OpenSSL 3.4 dependency.

For example, an executable might internally reference:

text

/nix/store/aaa-openssl-3.0/lib/libssl.so

Another might reference:

text

/nix/store/bbb-openssl-3.4/lib/libssl.so

They don't need to compete for the same global library.

This is an important architectural difference.

Nix doesn't rely on a global collection of libraries being compatible with every application.

Instead, applications carry references to their specific dependencies.

The resulting dependency graph is stored in the Nix store.

This is what people mean when they say Nix solves dependency hell.

There are limitations, though: software with hardcoded filesystem paths, dynamic plugin loading, or assumptions about system libraries may need patches or wrappers.

6. What are profiles, and how does Nix install software without modifying your system?

This is another very important part of the architecture.

Suppose you run:

bash

nix profile install nixpkgs#firefox

Nix downloads or builds Firefox and puts it into the store.

But how do you actually execute it?

You don't want to type its entire store path every time:

bash

/nix/store/abc123-firefox/bin/firefox

Instead, Nix creates a profile.

A profile is essentially a collection of symbolic links to packages in the Nix store.

Conceptually:

text

~/.nix-profile/
├── bin/
│   ├── firefox -> /nix/store/abc123-firefox/bin/firefox
│   └── git -> /nix/store/def456-git/bin/git
└── share/

The profile is added to your PATH.

Now you can simply type:

bash

firefox
git

The actual software remains in /nix/store.

The profile merely exposes it to your environment.

Why this enables rollbacks

Imagine you update Firefox.

Nix doesn't overwrite the old Firefox installation.

It creates a new package and updates the profile to reference the new version.

Conceptually:

text

Profile generation 1
  Firefox 1.0

Profile generation 2
  Firefox 2.0

Profile generation 3
  Firefox 3.0

If something breaks, you can switch back to an earlier generation.

bash

nix profile history
nix profile rollback

The old software is still available because it was never overwritten.

This is also why Nix has garbage collection.

bash

nix-collect-garbage

Garbage collection removes store objects that are no longer reachable from protected references, such as profiles and other GC roots.

It doesn't simply delete everything you aren't currently executing.

The official documentation explains these mechanisms in more detail.

Nix & NixOS

+2

7. Now the interesting part: why does Nix work on different operating systems?

This is probably the most interesting architectural decision behind Nix.

Nix is designed to manage software independently of the operating system's native package manager.

Let's compare the traditional approach with Nix.

Traditional Linux package manager

On Ubuntu:

text

APT
 ├── Downloads .deb packages
 ├── Installs into /usr
 ├── Uses Ubuntu package metadata
 └── Uses Ubuntu system libraries

On Arch:

text

Pacman
 ├── Downloads Arch packages
 ├── Installs into /usr
 ├── Uses Arch package metadata
 └── Uses Arch system libraries

These package managers are tightly integrated with their respective distributions.

APT understands Debian packages.

Pacman understands Arch packages.

Their package databases and conventions are different.

Nix

Nix takes a different approach:

text

                  Nix
                   |
          Nix expression language
                   |
                Nixpkgs
                   |
             Build system
                   |
               /nix/store

The same Nix package description can be evaluated on different operating systems.

For example:

text

             Same package definition
                       |
             ---------------------
             |         |         |
           Linux    macOS     Linux
          x86_64    ARM64     ARM64
             |         |         |
             v         v         v
          Linux     Darwin     Linux
          binary    binary     binary

The package definition can select different implementations depending on the target platform.

For example, a package might have:

nix

stdenv.isLinux
stdenv.isDarwin

These expressions let package definitions behave differently depending on the operating system.

A package might use:

- Linux-specific dependencies on Linux.
- Apple frameworks on macOS.
- Different compiler flags.
- Different build scripts.
- Different source patches.

The package manager is the same, but the resulting binaries are platform-specific.

This distinction is essential:

Nix is portable. Individual Nix packages are not necessarily portable across operating systems.

A Linux executable does not magically become a macOS executable just because it is managed by Nix.

8. Why doesn't Nix care whether you're using Ubuntu, Arch, Fedora, or Debian?

Let's look at what an operating system actually provides to an application.

A Linux application generally needs:

1. A Linux kernel.
2. A compatible CPU architecture.
3. A compatible executable format (usually ELF).
4. A compatible system-call interface.
5. The libraries and runtime dependencies it needs.
6. A filesystem on which it can execute.

It does not fundamentally need Ubuntu, Arch, or Fedora.

Those distributions are different ways of assembling and managing a Linux operating system.

They provide different package managers, repositories, default libraries, configurations, and system conventions.

But they share the Linux kernel interface.

Nix exploits this separation.

The /nix directory is the secret

Nix installs its store in a predictable location:

text

/nix/store

This is important because Nix-built software can reference dependencies using absolute paths.

For example:

text

/nix/store/abc123-glibc/lib/...
/nix/store/def456-openssl/lib/...
/nix/store/ghi789-python/bin/python

These paths are independent of whether the host distribution puts its libraries in:

text

/usr/lib

or:

text

/usr/lib64

Nix packages can use their own dependency libraries rather than depending on the host distribution's versions.

In other words, Nix creates something resembling a self-contained software ecosystem inside your existing operating system.

usenix.org (https://www.usenix.org/event/hotos07/tech/full_papers/dolstra/dolstra_html?utm_source=chatgpt.com)

There is an important subtlety here.

Nix does not contain its own Linux kernel.

It still relies on the host Linux kernel to execute Linux programs.

And it doesn't eliminate every dependency on the host. For example, graphics drivers, hardware interfaces, some system services, and applications that interact with the desktop may need host integration.

But the majority of ordinary software dependencies can be managed inside the Nix store.

What about glibc?

This is where Nix gets particularly interesting.

Suppose you have:

text

Ubuntu:
  glibc 2.x

Arch:
  glibc 2.y

A conventional binary compiled against one environment may not work correctly in another.

Nix can build an application against a particular glibc version and include that glibc in the Nix store.

The executable can then reference the Nix-managed runtime rather than relying on whichever glibc happens to be installed in /usr/lib.

Conceptually:

text

Application
    |
    v
/nix/store/...-glibc/
    |
    v
Linux kernel

This is one reason Nix is useful for distributing software across different Linux distributions.

However, there are exceptions. The Linux dynamic loader, kernel interfaces, device access, graphics stack, and external system integrations can still introduce compatibility requirements.

9. But how does Nix work on macOS?

Now let's switch operating systems.

macOS is not Linux.

It has:

- A different kernel (XNU).
- A different executable format (Mach-O).
- Different system libraries.
- Different system frameworks.
- Different conventions for applications.
- Different hardware and system interfaces.

So how can Nix work there?

Because the Nix package manager itself is not dependent on Linux.

It is a program that can be compiled to run on different operating systems.

The Nix project supports different platform targets, including:

text

x86_64-linux
aarch64-linux
x86_64-darwin
aarch64-darwin

The naming convention means:

Target | Meaning
x86_64-linux | 64-bit Intel/AMD Linux
aarch64-linux | ARM64 Linux
x86_64-darwin | Intel macOS
aarch64-darwin | Apple Silicon macOS

These targets describe different environments in which software can be built.

The Nix package definitions account for these differences.

For example, a package may need:

nix

buildInputs =
  if stdenv.isDarwin then
    [ darwin.apple_sdk.frameworks.Security ]
  else
    [ openssl ];

This is illustrative Nix code.

It says that the package should use a macOS framework on Darwin and OpenSSL on other platforms.

The actual implementation depends on the package.

The important difference: the output is different

Imagine installing Git through Nix.

On Linux:

text

/nix/store/...-git/
  bin/git
  lib/

On macOS:

text

/nix/store/...-git/
  bin/git
  lib/

The directory structure can look very similar.

But internally, the executable is different.

Tux Racer Penguin Linux Foundation PNG

Linux

- ELF executable
- Linux runtime
- Linux system interfaces

Apple Computer Icons PNG

macOS

- Mach-O executable
- Darwin runtime
- Apple system interfaces

Nix knows which platform it is running on and selects or builds the appropriate package.

This is the fundamental reason the same package-management system can operate on both Linux and macOS.

The Nix installer also handles operating-system-specific requirements.

On Linux, a multi-user installation can use a daemon and build users.

On macOS, the installer must account for Apple's filesystem and security architecture, including the read-only system volume on modern macOS.

The official installer documentation describes these platform-specific installation arrangements.

Nix & NixOS

+2

10. How does Nix actually install itself without replacing your operating system?

This is worth understanding because it explains why you don't need to install NixOS to use Nix.

Imagine your Ubuntu installation:

text

/
├── bin/
├── boot/
├── dev/
├── etc/
├── home/
├── lib/
├── opt/
├── usr/
├── var/
└── nix/

Nix creates its own environment inside /nix.

It doesn't need to replace:

- Your kernel.
- Your bootloader.
- Your desktop environment.
- Your init system.
- Your existing package manager.
- Your existing system configuration.

It can coexist with them.

On a typical multi-user installation, the architecture looks like this:

text

                 Your Linux system
                        |
              ---------------------
              |                   |
           APT/Pacman            Nix
              |                   |
          /usr, /etc          /nix/store
                                  |
                            Nix daemon
                                  |
                         Build environments
                                  |
                            Nix profiles

The Nix daemon is particularly interesting.

In a multi-user installation:

- Normal users can request package installations.
- The daemon performs privileged store operations.
- Dedicated build users isolate builds from one another.
- Multiple users can share packages in the store.

This means you can use Nix without giving every build process unrestricted administrative access.

The daemon is not mandatory for every installation, though. Single-user installations also exist.

Nix & NixOS

+1

11. Then what is NixOS? Is it the same thing?

No. This is a distinction that confuses almost everyone initially.

There are three related things:

Name | What it is
Nix | The package manager and build system
Nixpkgs | The collection of package definitions
NixOS | A Linux distribution built around Nix

You can install Nix on Ubuntu without installing NixOS.

But NixOS takes the concept much further.

Traditional Linux distribution

On Ubuntu, for example:

text

Ubuntu
 ├── Linux kernel
 ├── APT
 ├── System packages
 ├── /etc configuration
 ├── System services
 └── Desktop environment

You typically configure the system through a mixture of package managers, configuration files, scripts, and administrative commands.

NixOS

On NixOS:

text

NixOS
 ├── Linux kernel
 ├── Nix package manager
 ├── Nixpkgs
 ├── Declarative system configuration
 ├── System services
 └── Desktop environment

You describe your desired system in a configuration file.

For example:

nix

{ config, pkgs, ... }:

{
  environment.systemPackages = with pkgs; [
    git
    firefox
    vim
    wget
  ];

  services.openssh.enable = true;

  networking.hostName = "my-computer";
}

Then you run:

bash

sudo nixos-rebuild switch

NixOS evaluates the configuration and builds a new system generation.

It doesn't just install Git and Firefox.

It manages the configuration of the operating system itself.

This is why NixOS can roll back much more than individual applications.

You can roll back an entire system configuration, including services and configuration files.

That is something ordinary Nix installations on Ubuntu or macOS do not provide automatically.

12. The killer feature: reproducible development environments

Now that you understand the architecture, let's look at why developers love Nix.

Imagine you are developing a project requiring:

text

Node.js 22
Python 3.12
PostgreSQL 16
GCC
CMake
OpenSSL

Normally, you install these dependencies manually.

Then someone else clones your project and has to reproduce your environment.

They might install different versions.

Your project might work on your computer but fail on theirs.

With Nix, you can describe the development environment in a file.

For example, create a flake.nix:

nix

{
  description = "My development environment";

  inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";

  outputs = { self, nixpkgs }:
    let
      system = "x86_64-linux";
      pkgs = import nixpkgs { inherit system; };
    in
    {
      devShells.${system}.default = pkgs.mkShell {
        packages = with pkgs; [
          nodejs_22
          python312
          postgresql_16
          gcc
          cmake
          openssl
        ];
      };
    };
}

Then:

bash

nix develop

Nix prepares the development environment.

You get access to the specified tools without having to install them globally into Ubuntu.

When you leave the shell, the environment variables and PATH changes associated with that development environment disappear.

The dependencies themselves remain safely in the Nix store.

What is flake.lock?

This is another critical piece.

A flake.nix describes your environment.

A flake.lock records the exact revisions of your inputs and their dependencies.

For example:

text

flake.nix
  |
  └── nixpkgs
        |
        └── flake.lock
              |
              └── Exact nixpkgs revision

This helps ensure that another developer uses the same package definitions.

It doesn't magically guarantee identical results on every machine: CPU architecture, operating system, external inputs, and nondeterministic build processes can still matter.

But it gives you a much stronger foundation for reproducibility.

Imagine cloning the same project on:

- Ubuntu.
- Arch.
- Fedora.
- macOS.

Each system can evaluate the same project definition, select its appropriate platform-specific dependencies, and construct a suitable development environment.

That is incredibly useful.

13. Is Nix really compatible with EVERY Linux distribution?

There is one important qualification.

Nix is highly portable, but saying it works on absolutely every Linux distribution and every machine would be inaccurate.

There are two separate compatibility questions:

A. Can the Nix package manager run on the operating system?

B. Can a particular Nix package run on that operating system?

These aren't the same question.

For example:

Environment | Nix support
Ubuntu | Yes
Debian | Yes
Fedora | Yes
Arch Linux | Yes
Gentoo | Yes
NixOS | Yes, built in
macOS Apple Silicon | Yes
macOS Intel | Depends on Nix version; not supported by the Nix 2.36 installation guidance
32-bit Linux | Not generally supported by current mainstream package configurations
Unusual embedded Linux | Depends on architecture and system capabilities

The current installation documentation recommends different installation methods depending on the platform.

For example, the recommended multi-user installation on Linux has requirements involving systemd and SELinux, while alternative single-user installations can be used on some systems without those requirements.

Nix & NixOS

+1

Also, a Nix package might support Linux but not macOS, or vice versa.

So Nix's portability doesn't mean every package supports every platform.

14. Putting everything together

Here is the complete mental model I want you to remember:

The Nix architecture

Nix language

Describes what should be built.

Nix evaluator

Evaluates expressions and produces derivations.

Nix build system

Builds dependencies and realizes derivations.

Immutable Nix store

Stores independently addressable package outputs.

Profiles and environments

Expose selected packages to users and projects.

The host operating system

Linux

macOS

NixOS

The most important concepts:

1. Isolation: Every package gets its own store path.
2. Immutability: Existing package installations aren't overwritten.
3. Dependency graphs: Applications reference the specific dependencies they need.
4. Reproducibility: Build inputs can be explicitly described and pinned.
5. Portability: The package manager operates independently of a distribution's native package manager.
6. Profiles: Packages are exposed through symbolic links rather than being installed into shared system directories.
7. Rollbacks: Previous package and configuration generations can be restored.

15. What I recommend learning next

If you want to genuinely understand Nix rather than just memorize commands, I would learn these concepts in this order:

Order | Concept | Why it matters
1 | Nix store | Understand where software lives
2 | Derivations | Understand how software gets built
3 | Nix language | Understand package definitions
4 | Nixpkgs | Understand where packages come from
5 | Profiles | Understand installation and rollbacks
6 | Flakes | Understand reproducible project configurations
7 | Dev shells | Understand practical development workflows
8 | NixOS modules | Understand declarative operating systems

Useful official resources:

- How Nix Works (https://nixos.org/guides/how-nix-works/?trk=article-ssr-frontend-pulse_little-text-block&utm_source=chatgpt.com) — the best starting point.
- Nix Reference Manual (https://nix.dev/manual/nix/2.36/introduction?utm_source=chatgpt.com) — technical details.
- Installing Nix (https://nix.dev/install-nix?utm_source=chatgpt.com) — installation across operating systems.

My suggestion: The next thing to understand is how Nix actually builds a package from source, including what a .drv file is, how store hashes are calculated, how dependencies are linked into executables, and how binary caches work.

Once you understand those four things, Nix stops seeming like magic and starts looking like a very elegant build and dependency-management architecture.
