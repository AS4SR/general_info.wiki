# Welcome to the general_info wiki!

This is a wiki for the **Autonomous Systems for S.P.A.C.E. R.O.B.O.T.I.C.S. Lab**!  
(a.k.a., Prof. Catharine ("Cat") McGhan's research lab @UC.)

...Why yes, that _is_ a super-long acronym up there. The full lab name is:
**Autonomous** **Systems** for **S**afe, **P**rovably **A**ccurate, **C**ross-disciplinary **E**ngineering **R**esearch **O**n **BO**unded, **T**rustworthy **I**ntelligence, and **C**onditions for **S**tability... **Lab**.

(You know you're in trouble when your acronym needs an acronym, no? ;)

## Recommended O/S and programs for editing/working on AS4SR projects:

If you want to do robotics work, it's recommended that you (1) get yourself a copy of Ubuntu ([14.04](http://releases.ubuntu.com/14.04/ubuntu-14.04.5-desktop-amd64.iso) or [16.04](http://releases.ubuntu.com/16.04/ubuntu-16.04.1-desktop-amd64.iso)) and install ROS ([indigo](http://wiki.ros.org/indigo/Installation/Ubuntu) for Ubuntu 14.04, [kinetic](http://wiki.ros.org/kinetic/Installation/Ubuntu) for Ubuntu 16.04).

Note that the [cmcghan/vagrant-rss](https://github.com/cmcghan/vagrant-rss/tree/ubuntu-16.04-xenial) repo has some files that will perform an auto-install of some dependencies for some of the projects, but beware -- the repo is continually a work-in-progress. Use branch `ubuntu-16.04-xenial` for the newest code (14.04 is supported by the `xenial` branch also, but deprecated somewhat, see the [README.md](https://github.com/cmcghan/vagrant-rss/blob/ubuntu-16.04-xenial/README.md) file).

### Development tools in Ubuntu:

Installation command to use at terminal prompt if editing files (under Ubuntu):

    sudo apt-get install git git-gui git-cola meld gitg giggle geany spyder

See [this other wiki page](https://github.com/cmcghan/vagrant-rss/wiki) for more information on what these programs are and can do for you.

---

## License modification:

Note that we use the **BSD 3-clause** license here. **This should not be changed**.

### Brief explanation for students:

For UC work, use the BSD 3-clause license that github.com supplies. For AS4SR projects, use `University of Cincinnati` as the copyright holder, and put your name in the `AUTHORS` and/or `CONTRIBUTORS` file.

As an example, the abbreviated one we use for all new, original work for this particular repository (`AS4SR/general_info`) is:

    # Copyright 2017 University of Cincinnati
    # All rights reserved. See LICENSE file at:
    # https://github.com/AS4SR/general_info
    # Additional copyright may be held by others, as reflected in the commit history.

### Longer explanation:

If you contribute to projects in this repository group and work at a UC institution, or on a project funded by a UC institution, then you are "covered" already under the copyright heading. It is recommended that, at minimum, you add your name to the `AUTHORS` file listing, in order to receive due credit for your work :)

If you work at another institution or company, or are helping in your own unfunded time off-the-clock, then you should be covered under the `"Additional copyright may be held by others, as reflected in the commit history."` line. Please add your name to the `AUTHORS` file listing. If you become a major contributor, then please do add your institution to the list at the top of the `LICENSE` file!

### Example templates:

Rather than reproducing the full `LICENSE` file every time at the top of each file, a minimal license heading can instead be included at the top of each (new or modified) file in the repository, referring back to the main `LICENSE` file.

e.g.:

    # Copyright <year> University of Cincinnati
    # All rights reserved. See LICENSE file at:
    # https://github.com/AS4SR/<name_of_project>
    # Additional copyright may be held by others, as reflected in the commit history.

or:

    # Copyright <year> University of Cincinnati, <your institution here>
    # All rights reserved. See LICENSE file at:
    # https://github.com/AS4SR/<name_of_project>
    # Additional copyright may be held by others, as reflected in the commit history.

or (if the file is wholly your own original work):

    # Copyright <year> <your institution here>
    # All rights reserved. See LICENSE file at:
    # https://github.com/<your_github_handle>/<your_github_repository>

### References:

As a start, see [this other wiki page](https://github.com/cmcghan/vagrant-rss/wiki) for an explanation of "from-scratch" license modification for a similar open-source project.

For general license text / the LICENSE copyright-owner(s)-wording, we use these two sources as a guideline:
* https://github.com/tulip-control/tulip-control/blob/master/LICENSE -- main text of the BSD 3-clause license
 * see also: https://github.com/tulip-control/tulip-control/blob/master/tulip/interfaces/omega.py
* https://scholar.uc.edu/about_request -- for UC institution and multi-institution text wording
 * see also: https://github.com/uclibs/curate/blob/develop/LICENSE

If you don't want to go looking, the main 'abbreviated' text examples are reproduced here:

    # Copyright by California Institute of Technology
    # All rights reserved. See LICENSE file at:
    # https://github.com/tulip-control/tulip-control

    ##########################################################################
    # Copyright 2016 University of Cincinnati
    # Copyright 2013 University of Notre Dame, Northwestern University, and Data Curation Experts
    # Additional copyright may be held by others, as reflected in the commit history.

---

## Contact:

If you have questions about this repository or documentation, or would otherwise like to contact the primary author (Cat McGhan), please do so at <cat.mcghan@uc.edu>! :)