Welcome to the urls wiki!
=================================================================
“A shell script is a computer program designed to be run by the Unix shell, a command-line interpreter. The various dialects of shell scripts are considered to be scripting languages. Typical operations performed by shell scripts include file manipulation, program execution, and printing text.”

================================================================


Configuring Repositories

Artifactory hosts three types of repository:

      a)  Local
      b) Remote
      c) Virtual

Local and remote repositories are true physical repositories, while a virtual repository is actually an aggregation of them used to create controlled domains for search and resolution of artifacts.

When creating any repository, you must specify its package type; this is a fundamental characteristic of the repository and can not be changed later. Once the repository type is set, Artifactory will index artifacts and calculate the corresponding metadata for every package uploaded which optimizes performance when resolving artifacts. Note that virtual repositories can only include repositories of the same type.




Local Repositories:

Local repositories are physical, locally-managed repositories into which you can deploy artifacts.

http://<host>:<port>/artifactory/<local-repository-name>/<artifact-path>

Remote Repositories:

A remote repository serves as a caching proxy for a repository managed at a remote URL (which may itself be another Artifactory remote repository). 

http://<host>:<port>/artifactory/<remote-repository-name>/<artifact-path>

To directly access artifacts that are already stored in the cache you can use the following URL:

http://<host>:<port>/artifactory/<remote-repository-name>-cache/<artifact-path>

Virtual Repositories:

A virtual repository (or "repository group") aggregates several repositories with the same package type under a common URL. 

When an artifact is requested from a virtual repository, the order in which repositories are searched or resolved is local repositories first, then remote repository caches, and finally remote repositories themselves.




Checksum-Based Storage:

Artifactory uniquely stores artifacts using checksum-based storage. 


A file that is uploaded to Artifactory, first has its SHA1 checksum calculated, and is then renamed to its checksum. It is then hosted in the configured filestore in a directory structure made up of the first two characters of the checksum. For example, a file whose checksum is "ac3f5e56..." would be stored in directory "ac"; a file whose checksum is "dfe12a4b..." would be stored in directory "df" and so forth. The example below shows the "d4" directory that contains two files whose checksum begins with "d4".


Artifactory's creates a database entry mapping the file's checksum to the path it was uploaded to in a repository.



Checksum-Based Storage:

Artifactory uniquely stores artifacts using checksum-based storage. 


A file that is uploaded to Artifactory, first has its SHA1 checksum calculated, and is then renamed to its checksum. It is then hosted in the configured filestore in a directory structure made up of the first two characters of the checksum. For example, a file whose checksum is "ac3f5e56..." would be stored in directory "ac"; a file whose checksum is "dfe12a4b..." would be stored in directory "df" and so forth. The example below shows the "d4" directory that contains two files whose checksum begins with "d4".


Artifactory's creates a database entry mapping the file's checksum to the path it was uploaded to in a repository.

