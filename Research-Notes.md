Few ongoing research activities with no particular timelines, unless some of the topics contribute to a release.

# Container Security Platform

- Rationale
  - Increased security for the Live CD ISO image
- Options considered
  - [gVisor](https://gvisor.dev/)
- Current Assessments
  - It slows down processing exponentially, based on document size and contents (6 minutes easily become ~30 minutes).
  - With Podman, it requires [disabling cgroups with a flag](https://github.com/google/gvisor/issues/311)
- Current Decision: Casually monitor gVisor development, not a priority at this time

# PDF manipulation library in the container

- Rationale
  - Potentially decrease memory usage
  - Potentially speed up conversion process
- Options considered
  - [MuPDF](https://github.com/messense/mupdf-rs)
  - [Pdfium](https://github.com/ajrcarey/pdfium-render)
- Current Assessments
  - Need to tweak `Pdfium` image scaling among other things such as figuring out streams compression
  - `MuPDF` requires a bit more research and experimentation than `Pdfium`
- Current Decision: Revisit in the future

# Sandbox Approach

- Rationale
  - Avoid deploying an additional container solution
  - Leverage native OS sandbox capabilities if possible
  - Potentially make the tool work natively on BSD systems (FreeBSD, OpenBSD, NetBSD)
- Options considered
  - On Windows, there's a [POC](https://github.com/trailofbits/flying-sandbox-monster) available demonstrating  Windows appcontainer (from [trialsofbits](https://github.com/trailofbits/))
  - [rusty-sandbox](https://codeberg.org/valpackett/rusty-sandbox) might be worth checking out
  - For options missing Linux support, there are rust wrappers available ([seccomp](https://man7.org/linux/man-pages/man2/seccomp.2.html) related)
- Current Assessments
  - Mac OS has deprecated sandbox_init, sandbox_exec
  - There are few [Rust crates](https://crates.io/keywords/sandbox) that need to be reviewed
- Current Decision: Continuous reading, not a priority at this time

# Providing an arm64 Live-CD

As of now, there's only a Live CD for amd64 machines and it ships with the "Entrusted Online Service" (Web interface for conversions).


Building an arm64 CD seems to be doable from an amd64 machine, but it'll require a strong will.
* I experimented with an Alpine 3.1.6.2 arm64 ISO image running under `QEMU`
* I was able to get through couple of steps with minor differences in comparison to the amd64 build process
* I run into couple of issues within a `chroot` environment (apt mirrors, few oddities, `podman` failing to extract the tar image)
  - It could be a mount that I forgot prior entering `chroot` (I can't use `systemd-spawn`, maybe there's a utility script that works fine with `OpenRC` based systems => All the mounting is done manually `devpts`, `proc`, `sys`, etc.).
  - If either Docker or `Podman` works, I'll streamline the arm64 and amd64 build processes later
* Once I'm able to successfully pull the container image within `chroot`(via `Docker` or `Podman`), then it's mostly about boot loader files that used to be copied from an Ubuntu host









