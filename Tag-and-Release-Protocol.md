# Tagging 
All pull request merges should be tagged after the fact to identify which particular files have been updated and to facilitate automated builds on dockerhub.  See the [Dockerhub Repository Integration](https://github.com/NGEET/docker-fates-tutorial/wiki/Dockerhub-Repository-Integration) wikipage for more information on automated builds.

## Tag Versioning Format
Tags should follow this general format: 
```
<prefix>-v.<x>.<y>.<z>
```
where:
- `prefix`: See [Prefixes](#prefixes) subsection below
- `x`: major stable update
- `y`: feature update
- `z`: bug fix update

For example: `gcc650-v.1.0.0` would the first major stable release for the gcc6.50-based baseos image.  

Note that tagging is somewhat subjective and updates should probably be discussed with other members of the dev team to come to a consensus on the update number.

### Prefixes

Use the following prefixes to identify the specific dockerfile that has been updated in the most recent pull request.  Note that each tag should have one prefix only.  That said, a given pull request may have multiple tags associated with it.

- `gccxxx`: Debian-based [GCC dockerhub](https://hub.docker.com/_/gcc/) base image version `xxx`
- `centosxxx`: [Centos dockerhub](https://hub.docker.com/_/centos) base image version `xxx`
- `ctsm`: Image based on CTSM host land model
- `cesm`: Image based on CESM host land model
- `e3sm`: Image based on E3SM host land model
- `fates`: Image 

## Steps to tag a PR

1. After merging PR, pull in latest changes and tags to your local master branch.  

    - `git checkout <ngeet/master branch>`
    - `git pull <ngeet/remote repo name> `

2. Verify that you have the latest tag available by comparing github release/tags page and using:

    - `git tag`

3. Create a new *annotated* tag for the currently checkout ngeet/master branch.  Annotated tags have been suggested by CSEG (for FATES) as they are full-featured objects in git and [have many features](https://git-scm.com/book/en/v2/Git-Basics-Tagging/#creating-tags).  Make sure to include a descriptive message.  It is recommended that you include the major programs and their version numbers that are included in the dockerfile build instructions (e.g. "OPENMPI_VERSION=2.1.5, ...") 

    - `git tag -a <prefix-v.x.x.x> -m "*put message here*"`

4. Push the tag to ngeet/docker-fates-tutorial remote:

    - `git push <ngeet/remote repo name> <prefix-v.x.x.x>`

    Theoretically you could push multiple tags at one time.

5. Go to the [release/tags page](https://github.com/NGEET/docker-fates-tutorial/tags) and check that the tag is there.

# Releases

Releases are created when the development team comes to an agreement that a set of recent updates constitutes a major stable update for the whole of the repo (i.e. for all dockerfiles).  As of this writing, they don't have a purpose outside of helping to chronologically mark these milestones.

## Release steps

1. Create a release based on the tag.  Click the ellipses on the far right and select 'create release'.

2. It's ok to just copy/paste the tag message and use that as the release message.  If this is a major changes that should be considered the latest 'stable', leave the 'pre-release' unchecked.  Check the 'pre-release' box if the change is an upgrade that has not been extensively used by users yet. 


