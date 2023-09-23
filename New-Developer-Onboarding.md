
## Links for resources requiring account access

* Developer access for OPERA PGE GitHub Repository: https://github.com/nasa/opera-sds-pge
     * Developers need a pre-existing public github account. This account name will be provided in the NAMS request form for access to our repo.
     * Developers need to submit a [NAMS request](https://nams.nasa.gov/) for the “AGCY NASA Github Collaborator Form” (https://nams.nasa.gov/nams/asset/227756/383426512)
     * On the NAMS form, for sponsor use Group Supervisor name
     * For **TEAMS & REPOSITORIES** provide the following:
         * https://github.com/nasa/opera-sds-pge
         * https://github.com/nasa/opera-sds-pcm
         * https://github.com/nasa/opera-sds-int

* Developer access to OPERA PGE Jenkins: https://opera-pge-ci.jpl.nasa.gov/
     * Must be behind JPL firewall to access
     * Request for read/write access must be made with OPERA sysadmin to have JPL account added
     * Once added, use JPL creds to log in

* Developer access to OPERA SDS Google Drive: https://drive.google.com/drive/u/0/folders/0APxbcZdC1sajUk9PVA
    * Contains SDS-wide documentation, meeting notes, schedules, etc…
         * Meeting notes and sprint planning details for PGE work also live here
    * Not super critical for developers to have access, but its a nice to have
    * Talk to your Group Supervisor about setting up the subscription for the Google suite. Once set up, developers need to request access to this drive using their Caltech email address.

* Developer access to Artifactory-FN: https://artifactory-fn.jpl.nasa.gov/ui/packages#/home
     * This is a stand-alone instance of Artifactory which we use to share artifacts with members of the team that are foreign nationals
     * The Algorithm Development Team (ADT) use this version of Artifactory to deliver their software container images and documentation
     * We also use it to deliver PGE software container images and documentation for use with PCM
     * Our Jenkins deployment pipeline is configured to automatically stage built images here
     * Read/write permissions to the site can be granted by OPERA SDS team members

* OPERA ADT Github Repo: https://github.com/opera-adt
     * This is the public repository for the SAS source code developed by ADT. 
     * Read access should be sufficient for OPERA PGE developers

## Useful background information

* Article describing the "Mixin" design pattern leveraged heavily by the OPERA PGE architecture
     * https://www.thedigitalcatonline.com/blog/2020/03/27/mixin-classes-in-python/
