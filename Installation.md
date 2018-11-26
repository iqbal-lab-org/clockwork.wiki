# Installation

Everything is intended to be run inside a
[Singularity](http://singularity.lbl.gov/) container.
Currently, the container must be built by the user, but in the future
versioned containers may be added to
[Singularity Hub](https://singularity-hub.org/).

## Dependencies

* [Singularity](http://singularity.lbl.gov/)
* [MySQL](https://www.mysql.com/) (not needed if you want to run pipelines on each sample individually)
* [nextflow](https://www.nextflow.io/)
* debootstrap to build the container (eg on Ubuntu `sudo apt install debootstrap`)


## Build the Singularity container

Run this to make the container `clockwork_container.img` (you must be inside the
directory `singularity/` for the build to work):

    cd singularity/
    sudo singularity image.create -s 8000 clockwork_container.img
    sudo singularity build clockwork_container.img clockwork_container.def