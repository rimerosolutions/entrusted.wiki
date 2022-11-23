The container image running inside the "sandbox solution" (Docker, Podman or Lima) needs to be protected:
* Coding practices
* Dockerfile security guidelines
* Software dependencies
* Bundled Linux packages versions
* etc. 

TL;DR: This page is about container image vulnerability scans, those vulnerabilities are usually related to software libraries.

# Approach

[Trivy](https://trivy.dev/) from [Aqua Security](https://www.aquasec.com/) is a decent tool for finding container image vulnerabilities.

Below is an example of how `Trivy` can be run.

```
podman run docker.io/aquasec/trivy image docker.io/uycyjnzgntrn/entrusted_container:0.2.5 > scan.log
```

# Schedule

Between each release, dated vulnerability assessments will be performed against the [Entrusted container image](https://hub.docker.com/r/uycyjnzgntrn/entrusted_container). 

The results will be published on this page in the [assessments section](#assessments).

# Assessments 

## entrusted-container 0.2.6

The report below was generated on `2022-11-22` with `Trivy`.

[entrusted_container_0.2.6.20221122.log](https://github.com/rimerosolutions/entrusted/files/10072650/entrusted_container_0.2.6.20221122.log)

## entrusted-container 0.2.5

The report below was generated on `2022-10-25` with `Trivy`.

[entrusted_container_0.2.5.20221025.log](https://github.com/rimerosolutions/entrusted/files/9865822/entrusted_container_0.2.5.20221025.log)


