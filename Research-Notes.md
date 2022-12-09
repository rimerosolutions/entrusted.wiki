Few ongoing research activities with no particular timelines, unless some of the topics contribute to a release.

# Container Security Platform

- Rationale
  - Increased security for the Live CD ISO image
- Options considered
  - [gVisor](https://gvisor.dev/)
- Current Assessments
  - This is **EXTREMELY** slow
    - By "extremely", we mean at least 5 times slower on let's say PDF documents with 100+ pages
    - This would be only valuable to very specific individuals, preferrably with very fast machines too
    - This was never tested with custom `seccomp` profiles, and that might even be "way slower"...
  - With Podman, it requires [disabling cgroups with a flag](https://github.com/google/gvisor/issues/311)
- Current Decision: Casually monitor gVisor development, not a priority at this time

# About Container images

None of the notes below are based scientific evidence, or proper benchmarks, **this is pure observation in the very specific context of the `Entrusted` application**.

## Computing resources

Musl-based Linux distributions such as Alpine appear to generaly be easier on both CPU and memory usage
* That shows up in the build process on a local machine
* That shows up during local testing

## Speed

`Glibc` based distributions appear to run "faster" (Debian vs. Alpine) -> No OCR enabled: 
* Processing the Void Linux handbook (PDF format) takes roughly ~28-30 seconds with Debian Bullseye
* This is equivalent to 34-39 seconds with Alpine Linux (3.16)

## Image size

It feels easier to also trim down the size of container images with Glibc-based distributions, as soon as you're doing dynamic linking with several "non-trivial" dependencies. 

- That could also be a personal bias based on having significantly more experience with a given distribution in comparison to Alpine Linux more specifically.
- It is also assumed that you're not trying to leverage a Linux distribution that "absolutely" requires programming languages such as Python or Perl. If only few administration tools depend on let's say `Python` or `Perl`, we can just delete those tools as we do not need/want to "administrate" anything.

##  Security

There are significantly less known security vulnerabilities discovered by scanning tools with Musl-based Linux distributions (i.e. Alpine Linux), in comparison to the other distributions (Centos/Fedora, Debian/Ubuntu, etc.).

- Alpine is usually very fast with security updates and doesn't install lots of tools or libraries by default
- Having to manually access reported vulnerability issues is painful with human judgement in question for "security enthousiasts"

# Providing an arm64 Live-CD

As of now, there's only a Live CD for amd64 machines and it ships with the "Entrusted Online Service" (Web interface for conversions).
* Couple of issues in `chroot` with either `Podman` or `Docker`
* It's not clear whether or not some of the problems are `Podman` or `Docker` bugs too...

This will be painful to make it work after few previous failed attempts. There are few remaining ideas to try, but this is whishful thinking at this point...




