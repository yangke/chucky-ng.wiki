chucky-ng
==============

Introduction
--
This program implements the missing check detection method named "Chucky".
Chucky statically taints source code and identifies anomalous or missing conditions linked to security-critical objects.
Chucky analyzes functions for anomalies. To this end, the usage of symbols
used by a function is analyzed by comparing the checks used in conjunction
with the symbol with those used in similar functions.Consult [here](http://chucky.readthedocs.org/) for more detail document.

Dependencies
--
+ joern >= 2.0 <https://github.com/fabsx00/joern>
+ joern-tools >=0.1 <https://github.com/fabsx00/joern-tools>
+ Neo4j 1.9 <http://www.neo4j.org>
+ Python 2.7

This version is for Debian & Ubuntu Linux only.

Fetch and Installation
--
Run the following command in the terminal:
From GIT repository first run

    $ sudo apt-get install git #skip this command if you have git already installed
    $ git clone https://github.com/yangke/chucky-ng.git
    
Usage
--
Suppose we have already parse the code and we have configured and started the neo4j database service.
(For parsing the code and database configuration please refer to the [document](http://joern.readthedocs.org/en/latest/) of [joern](https://github.com/fabsx00/joern). Don't worry, the Following quick start example will also mention a little about this.)

    $ cd chucky-ng/chucky
    $ python chucky.py [-h] [-i {function,callee,parameter,variable}]
                 [-n N_NEIGHBORS] [-c CHUCKY_DIR] [--interactive] [-l LIMIT]
                 [-d | -v | -q]
                 identifier
Example: 

    $ python chucky.py -i parameter -n 25 --interactive length
    
positional arguments:

    identifier            The name of the identifier (function name or
                        source/sink name)

optional arguments:

    -h, --help            show this help message and exit
    -i {function,callee,parameter,variable}, --identifier-type {function,callee,parameter,variable}
                        The type of identifier the positional argument
                        `identifier` refers to.
    -n N_NEIGHBORS, --n-neighbors N_NEIGHBORS
                        Number of neighbours to consider for neighborhood
                        discovery.
    -c CHUCKY_DIR, --chucky-dir CHUCKY_DIR
                        The directory holding chucky's data such as cached
                        symbol embeddings and possible annotations of sources
                        and sinks.
    --interactive         Enable interactive mode. Under this mode you can talk to chucky and run the analysis step by step.
    -l LIMIT, --limit LIMIT
                        Limit analysis to functions with given name
    -d, --debug           Enable debug output.
    -v, --verbose         Increase verbosity.
    -q, --quiet           Be quiet during processing.
    
    
To get a quick start, please see [A Quick Start Example](https://github.com/yangke/chucky-ng/wiki/A-Quick-Start-Example).

For the orginal idea, you can refer to [Chucky: Exposing Missing Checks in Source Code for Vulnerability Discovery](http://user.informatik.uni-goettingen.de/~fyamagu/pdfs/2014-oakland.pdf)
 Fabian Yamaguchi, Christian Wressnegger, Hugo Gascon, and K. Rieck
*ACM Conference on Computer and Communications Security (CCS)*

This modified version of Chucky is based on the [original version](https://github.com/a0x77n/chucky-ng) written by Alwin Maier and [Fabian Yamaguchi](http://codeexploration.blogspot.de/).

About the Modification.
--
1. Refactor to clean the middle code.
    * Replace sally embedding module by pure python(transplant the code witten by Fabian) to remove the data exchange cost on disk.
    * Fix some bug and make it more robust.
2. Rewirte the KNN class to support the neighborhood selection strategy:
    * Leverage name(file name or function name) information and caller set information when it's usefull.
    * Kick some name irrelevant functions out, and set a robust multiselective threshold for the recomandation of good candidate.  

Consult this [paper](http://pan.baidu.com/s/1kTwt9mJ), if you are interested in it. 
For more information or bug report please do not hesitate to contact me. Ke Yang(123yangke321@sina.com) 
 
Still trying to update the wiki document.
