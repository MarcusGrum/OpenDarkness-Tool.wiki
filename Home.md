Welcome to the OpenDarkness-Tool wiki!

# Short Description

SME are lacking in knowledge, overview and systematic approach to recognize and trade-off chances and risks of an open innovation project. Hence, especially SME are challenged with lots of burdens. Those have to be known, their influence on the project success evaluated, and correctly treaded in order to be strong in innovation. A missing methodological approach leads to the following negative: 

1) SME can not recognize risks and because of their uncertainty miss possible potentials of a collaboration in open innovation projects. 

2) SME do not consider risks and because of negative surprisings, their willingness shrinks to participate in open innovation projects. Further, they miss positive effects as well. Especially here, "dark sides" of innovations have to be faced in comparison to the use of that collaboration.

Faced with this background, the "OpenDarknessTool" shall help SME to trade-off chances and risks of open innovation projects in specific situations, in general and as they need to. This includes organizational, judicial, process and knowledge relevant issues. In consequence, their assurance level and self-awareness in the collaboration with external parties and resources will rise. Further, concrete options for improvement empower SME to use positive effects of chances and avoid negative effects of risks such that their power to innovate successfully and efficiently is strengthened.

# Features

So far, the OpenDarknessTool provides the following:

*    A first, fast look with help of testing account "Max Mustermann"
*    Registration over OpenDarkness Community for free
*    Unlimited creation and modification of project evaluations
*    Methodological, systematical, guided processing of project evaluation
*    Consideration of empirical proofed influence factors
*    Saving as cloud service for empirical improvement of the community
*    Company specific determination of proximity, formalization and risk tendency
*    Project specific determination of chances, risks and derivation of optimization possibilities
*    Project specific determination of chance improvement evaluations and risk improvement evaluations
*    Project specific graphical visualization (1 risk tendency, 1 cooperation type, 6 matrices, 6 benchmarking, 8 Ranking visualizations)
*    Creation of rankings of project opening variations
*    Open Project benchmarkings
*    PDF export of evaluations, graphics and data
*    Language support: German
*    OS support: Mac, Windows
*    Local Program Execution (no installation necessary)
*    Frequently Asked Questions im tool description
*    Community-Support
*    Development as OpenSource-Project (GNU General Public Licence V3.0)

# Installation

First of all: We need to check a few things in advance!
Some developers might have them already, but here is a list of things you will need to be able to play with and improve the software/tool.
In the following, you can find dependencies and required software. Then, some help is given for the installation, and links to sites that’ll help to get through the installation process.
During the installation process, you will have to ‘clone’ this repository into your directory, in order to be able to code.

## Dependencies:
* Which “Python” do you need?
    + Python 2.7 (NOT Python 3.??)  
        * 	The code is written in Python 2.7. If you want to use 3.?? You’ll need to parse the code, though.
        * 	‘pip’ should be install at the same time (included in newer versions of Python). You’ll need it to install some packages with the help of ‘pip’later.
Python-packages:
        * 	Just use the requirements.txt to install all the needed stuff.
        * 	Not A Must: Virtual Environment for Python for those who want to stay clean.
* Which Software do you need in addition?
    +	MySQL
        *	MySQL 
        *	MySQL-Connector for Python
    +	Git
        *	Obviously ☺
        *	(Probably Git-Hub too)
## Installation instructions:
### Windows:
1.	Python:
    +	HTML resource: https://www.python.org/downloads/
2.	Pip:
    +	HTML resource: ☺  https://www.python.org/downloads/
        *	It already comes with the installation of any Python2 above 2.7.9.
        *	If you really want to use an older version of Python, here are the instructions given: https://pip.pypa.io/en/stable/installing/	
3.	MySQL:
    +	HTML resource (basic): https://dev.mysql.com/downloads/installer/
    +	HTML resource (connector-python): https://dev.mysql.com/downloads/connector/python/ 
        *	OR via pip in the command line: pip install mysql-connector 
4.	Git:
    +	HTML resource: https://git-scm.com/downloads 
        *	Choose “Windows” below downloads and that’s it. Just install it and use Git-Bash to use the terminal for your git-work.
### Linux:
1.	Python:
    +	HTML resource: not need, comes with Linux already, use terminal for further operations:

        - 	Check Python installation (in terminal): $ python --version
        - 	If it is above 2.7.9, you are good. Pip is already installed
        - 	If you are below 2.7.9 you have to update to a newer version:
            *	Remove the old one: $ sudo apt-get remove python2.”your version in here”
            *	Install the new one: $ sudo apt-get install python2.7 
2.	Pip:
    +	HTML resource: see 1. Python ☺
3.	MySQL:
    +	HTML resource (basic): https://dev.mysql.com/doc/refman/5.7/en/linux-installation.html 
i.	Just follow your installation routine, like the ‘APT’-repository: https://dev.mysql.com/doc/mysql-apt-repo-quick-guide/en/ 
    +	HTML resource (connector-python): pip install mysql-connector
4.	Git:
    +	HTML resource: https://git-scm.com/downloads 
### Mac: 
1.	Python:
    +	HTML resource: http://python-guide-pt-br.readthedocs.io/en/latest/starting/install/osx/ 
    +	Just follow that awesome guide. Helped me a lot!
2.	Pip: Comes with the installation of Python over Homebrew, as explained above.
3.	MySQL:
    +	HTML resource (basic): https://dev.mysql.com/downloads/mysql/5.1.html#macosx-dmg 
    +	HTML resource (connector-python): http://www.dougsparling.org/python-install-mysql-connector-mac-osx/ 
    +	Just follow the descriptions. Easy!
4.	Git:
    +	HTML resource: https://git-scm.com/downloads 
### The CODE:
*	Clone this repository to your file system with 
`Git clone https://github.com/MarcusGrum/OpenDarkness-Tool.git`

*	Create database with help of sql dump
`opendarkness_db.sql`

*	Modify connections in configuration files
`odconfig.ini`

* Last but not least:
Use ‘pip’ to install all the requirements, hence packages, for your Python to be able to run the code and use it.
Just execute the following command inside the terminal/command line:
pip install -r requirements.txt

* What If I want to use a “virtual environment” for my code?
Well, then do it! You got almost all tools to be able to do that. You just need to install ‘virtual environment’ over ‘pip’ and then follow one of instructions given respectively for your operating system.
HTML resource (one of many): 
•	Installation: https://virtualenv.pypa.io/en/stable/installation/ 
•	Use: https://virtualenv.pypa.io/en/stable/userguide/ 
* What if I want to make changes to the database?
Do so, but update the SQL-schema, please. So, everybody can follow. SQL-Power-Architect can be a great help.
HTML resource: http://www.sqlpower.ca/page/architect 

Thanks for reading! ☺
 If you need some other questions to be answered, do not hesitate and contact us.

Have fun!

# Important Links

* opendarkness.de
* lswi.de
