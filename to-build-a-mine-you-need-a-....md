ex novo

pre-requisites (see https://intermine.readthedocs.io/en/latest/system-requirements/software/)
Software	At least	Purpose
Git	1.7	check out and update source code
Java SDK	8	build and use InterMine
Tomcat	8.5.x	website
PostgreSQL	9.3.x	database
Perl	5.8.8	run build scripts
Maven	3.0.5	manage local dependencies
SOLR	7.2.1	search engine


1) choose a name
e.g. Iris

2) create a github repo with you mine name
use script make_mine in repository intermine-scripts
e.g. ./intermine-scripts/make_mine IrisMine 

3) create a mine properties file (to store database connection info, plus tomcat manager u/p and initial userprofile adm)

4) create needed databases
e.g.
createdb -h localhost -U modmine ithrivemine
createdb -h localhost -U modmine items-ithrivemine
createdb -h localhost -U modmine userprofile-ithrivemine

5) update project.xml (with your sources)

6) if you need additional sources (not available in the core intermine, see https://github.com/intermine/intermine/tree/dev/bio/sources):
a) create a new repository e.g. irismine-sources
b) for each new source you need to load:

  

