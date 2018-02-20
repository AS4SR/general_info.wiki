# Welcome to the general_info wiki!

This is a wiki for the **Autonomous Systems for S.P.A.C.E. R.O.B.O.T.I.C.S. Lab**!  
(a.k.a., Prof. Catharine ("Cat") McGhan's research lab @UC.)

...Why yes, that _is_ a super-long acronym up there. The full lab name is:
**Autonomous** **Systems** for **S**afe, **P**rovably **A**ccurate, **C**ross-disciplinary **E**ngineering **R**esearch **O**n **BO**unded, **T**rustworthy **I**ntelligence, and **C**onditions for **S**tability... **Lab**.

(You know you're in trouble when your acronym needs an acronym, no? ;)

## Wiki Table of Contents:

Available here: [https://github.com/AS4SR/general_info/wiki](https://github.com/AS4SR/general_info/wiki)

## Recommended O/S and programs for editing/working on AS4SR projects:

If you want to do robotics work, it's recommended that you (1) get yourself a copy of Ubuntu ([14.04](http://releases.ubuntu.com/14.04/ubuntu-14.04.5-desktop-amd64.iso) or [16.04](http://releases.ubuntu.com/16.04/ubuntu-16.04.1-desktop-amd64.iso)) and install ROS ([indigo](http://wiki.ros.org/indigo/Installation/Ubuntu) for Ubuntu 14.04, [kinetic](http://wiki.ros.org/kinetic/Installation/Ubuntu) for Ubuntu 16.04).

Note that the [cmcghan/vagrant-rss](https://github.com/cmcghan/vagrant-rss/tree/ubuntu-16.04-xenial) repo has some files that will perform an auto-install of some dependencies for some of the projects, but beware -- the repo is continually a work-in-progress. Use branch `ubuntu-16.04-xenial` for the newest code (14.04 is supported by the `xenial` branch also, but deprecated somewhat, see the [README.md](https://github.com/cmcghan/vagrant-rss/blob/ubuntu-16.04-xenial/README.md) file).

### Development tools in Ubuntu:

Installation commands to use at terminal prompt if editing files (under Ubuntu):
* Git-related tools:  
`sudo apt-get install git git-gui git-cola meld gitg giggle`
* GUI version of apt(-get) and general IDEs:  
`sudo apt install synaptic; sudo apt install geany geany-plugin-spellcheck spyder`
* Text editors (gedit; Brackets: [link](http://brackets.io/), [link](https://github.com/adobe/brackets/wiki/Brackets-Linux-Guide)):  
`sudo apt install gedit; sudo add-apt-repository ppa:webupd8team/brackets; sudo apt update; sudo apt install brackets`
* PyCharm (community version) Python IDE ([link](http://ubuntuhandbook.org/index.php/2017/03/pycharm-2017-1-released-how-to-install-it-via-ppa/), [main link](https://www.jetbrains.com/pycharm/), [edu link](https://www.jetbrains.com/pycharm-edu/quickstart/installation.html)):  
`sudo sh -c 'echo "deb http://archive.getdeb.net/ubuntu $(lsb_release -sc)-getdeb apps" >> /etc/apt/sources.list.d/getdeb.list'`  
`wget -q -O - http://archive.getdeb.net/getdeb-archive.key | sudo apt-key add -`  
`sudo apt update; sudo apt install pycharm`

See [this other wiki page](https://github.com/cmcghan/vagrant-rss/wiki) for more information on what these programs are and can do for you.

---

## License modification:

Note that we use the **BSD 3-clause** license here. See [the LICENSE file for this repository](https://github.com/AS4SR/general_info/blob/master/LICENSE) for an example of what this should look like. **Once this license file has been created, this license file should not be changed.**

### Brief explanation for students:

For UC work, use the BSD 3-clause license that github.com supplies and modify it accordingly -- for AS4SR projects, use `University of Cincinnati` as the copyright holder (for an example, see [the LICENSE file](https://github.com/AS4SR/general_info/blob/master/LICENSE) discussed above).

Then, put your name in the `AUTHORS` and/or `CONTRIBUTORS` file.

In every file you create (or modify) after that, you should add the abbreviated license pointer to the top of that file. As an example, the abbreviated one we use for all new, original work for this particular repository (`AS4SR/general_info`) is:

    # Copyright 2017 University of Cincinnati
    # All rights reserved. See LICENSE file at:
    # https://github.com/AS4SR/general_info
    # Additional copyright may be held by others, as reflected in the commit history.

### Longer explanation:

If you contribute to projects in this repository group and work at a UC institution, or on a project funded by a UC institution, then you are "covered" already under the copyright heading (and sending us pull requests is explicit and tacit agreement to the CLA). However, it is recommended that, at minimum, you add your name to the `AUTHORS` file listing, in order to receive due credit for your work :)

If you work at another institution or company, or are helping in your own unfunded time off-the-clock, then you should be covered under the `"Additional copyright may be held by others, as reflected in the commit history."` line.
* If you are working on your own personal copy, then please add your name to the `AUTHORS` file listing.
* If you make major changes to the files, or add new files, on the order of being a major contributor, you have two options:
    * If you wish to become a contributor and push your changes to one of our main repositories, then you will be subject to our CLA (Contributor License Agreement). **The act of submitting to us a pull request is explicit and tacit agreement to our CLA.** (More information will be added shortly, but in plain english: by submitting a pull request, you are declaring that the code and other files you are contributing is yours, you are declaring that you have the right to license what you are contributing, you are agreeing to license your contribution under the license for that project, and you are granting the right to distribute your contribution with the project code.)
    * If you are keeping your repository separate, then please add an institutional license file of your own (e.g., `LICENSE-2`) to the top-level directory of the repository, with your institution listed in that new license file. You must keep the original `LICENSE` file in your repository, without modification. It is recommended that you also create a `README.md` or `README.txt` file (or modify the pre-existing file) and add an explanation that the original code is Copyright (c) University of Cincinnati, and that your institution retains copyright (via the new license file, or whatever form your copyright interest takes) for the modifications you have made to the original code.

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

(And some references on the CLA stuff, if you're interested in reading up more on it: [link](https://www.quora.com/If-I-make-a-project-with-the-MIT-license-do-contributors-own-the-code-that-they-commit), [link](https://softwareengineering.stackexchange.com/questions/308909/how-to-manage-copyright-notices-from-contributors-to-a-bsd-licensed-project), [link](https://docs.google.com/forms/d/e/1FAIpQLSd7JzGhGR-B9pFrg2byt2tnRjMqJtpnA0Yktl4dwy0-4tGo8g/viewform?formkey=dGUwejFfbDhDYXR4bVFMRG1TUENqLWc6MQ), [link](http://www.openucx.org/wp-content/uploads/2016/01/ucx-individual-contributor-agrement-v1.3.pdf), [link](https://jacobian.org/writing/contributor-license-agreements/), [link](https://softwareengineering.stackexchange.com/questions/185566/does-a-bsd-licensed-project-need-a-signed-statement-from-each-contributor) )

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