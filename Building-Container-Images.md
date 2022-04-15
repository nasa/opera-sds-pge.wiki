The primary delivery artifacts for the OPERA PGE Subsystem consist of per-PGE Docker images which "layer" the opera-sds-pge repository code on top of existing SAS images. This page details the process for building and executing these containers. 

Typically, this process is carried out automatically by the Jenkins CI/CD pipeline when a new release is created (see [Creating a Release](https://github.com/nasa/opera-sds-pge/wiki/Creating-a-Release)), however, manual creation of images is important for troubleshooting PGE/SAS integration issues, as well as performing demos of PGE release.

## Environment setup
If you have not already, consult the TBD page on setting up a development environment for the opera-sds-pge repository. This page assumes that the reader already has a copy of the repository checked out and ready to build.

## Preconditions
As mentioned above, the PGE Docker image build process involves layering PGE code and functionality into an existing Docker image containing the corresponding SAS. For OPERA, SAS images are pulled down from the JPL Artifactory-FN so a working user account for the site is required. Contact a PGE developer to request access, but note that access is only available for current JPL employees.

### Setting up Artifactory-FN Authentication
Once your Artifactory-FN account is provisioned, we need to configure the local Docker installation to authenticate itself to AF so it can pull down the SAS images on which the PGE images will be based on.

Within your home directory, copy (or append) the following contents to `~/.docker/config.json`:

```
{
    "auths": {
            "artifactory-fn.jpl.nasa.gov:16001": {
            "email": "<email address for AF account>"
        }
    },
    "credsStore": "desktop"
}
```

Once added, run `docker login atifactory-fn.jpl.nasa.gov:16001`, and provide your Artifactory-FN username and password (typically the same as your JPL LDAP credentials). This will authenticate Docker to the Artifactory endpoint for pulling images, and the credentials should become cached locally so `docker login` does not need to be rerun before every build attempt.

