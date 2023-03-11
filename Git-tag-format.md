<sup>This is a copy of [the same page at the Storeman Installer wiki](https://github.com/storeman-developers/harbour-storeman-installer/wiki/Git-tag-format), except for the exemplary RPM name.</sup>

### Summary

For releases git tags are used which conform to `<version>` being a [semantic version](https://semver.org/), e.g., `1.2.4` as a tag name, which results at Jolla's OBS ([build.merproject.org](https://build.merproject.org/) which provides solely the [`tar_git`](#analysis-of-tar_git) plug-in) in, e.g., `sfos-upgrade-1.2.4-1.13.1.jolla.noarch.rpm` as the resulting RPM file name, with its spec file initially containing `Version: 1.2.4` and `Release: <release>`, but the release is overwritten later in the build process.

The <release> field is comprised of a natural number greater or equal to 1, which might be prefixed with {alpha,beta,rc,release} (e.g., "beta3") and may additionally be postfixed with a plus character ("+"), the name of the packager and a release number chosen by her (e.g., "rc2+jane4").  `{alpha|beta|rc|release}` indicates the expected status of the software.  No other identifiers shall be used for any published version, but for the purpose of testing infrastructure other nonsensical identifiers as `adud` may be used, which do *not* trigger a build at GitHub and OBS, when configured accordingly; mind the sorting (`adud` < `alpha`).

Because alpha, beta, rc (release candidate) and release versions are tagged the same (just `<version>`), the version number must be stubbornly increased in the spec file and the corresponding git tag for all {alpha|beta|rc|release} versions to achieve the correct order of releases; i.e., solely increasing the `<release>` is not sufficient!

A proper way out of this dilemma is to use [the extended git tag naming scheme as described for Storeman](https://github.com/storeman-developers/harbour-storeman/wiki/Git-tag-format).


### Analysis of `tar_git`

[Documented at the Storeman Wiki](https://github.com/storeman-developers/harbour-storeman/wiki/Git-tag-format#analysis-of-tar_git).