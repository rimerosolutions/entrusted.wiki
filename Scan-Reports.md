The "sandbox" provided by the container solution (Podman, Docker or Lima) need to be kept up to date as often as possible in order to mitigate security risks.

For "Entrusted" itself, the `entrusted-container` component is "the document sanitizer", running within the sandbox.
- It is important to keep "the document sanitizer" as secure as possible
- When vulnerabilities are found inside the container image of "the document sanitizer", impacts need to be assessed as well as opportunities to release patches

# Approach

[Trivy](https://trivy.dev/) from [Aqua Security](https://www.aquasec.com/) is a decent tool for finding container vulnerabilities.

Below is an example of how `Trivy` can be run.

```
podman run docker.io/aquasec/trivy image docker.io/uycyjnzgntrn/entrusted_container:0.2.5 > scan.log
```

# Schedule

Between each release, dated vulnerability assessments will be performed against the [Entrusted container image](https://hub.docker.com/r/uycyjnzgntrn/entrusted_container). 

The results will be published on this page in the [assessments section](#assessments).

# Assessments 

## entrusted-container 0.2.5

The report below was generated on `2022-10-25` with `Trivy`.

[entrusted_container_0.2.5.20221025.log](https://github.com/rimerosolutions/entrusted/files/9865822/entrusted_container_0.2.5.20221025.log)


