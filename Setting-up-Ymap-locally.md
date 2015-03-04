Ymap should work on any *nix environment. It may work on Windows, though it was not tested. The biggest problem seems to be samtools (which are no cross platform), but that perhaps can be [solved with Cygwin](http://azaleasays.com/2014/09/29/install-samtools-in-cygwin/).

1. Install and set up Apache. Run Apache with the basic configuration to make sure it works with [http://localhost/](http://localhost/). (On Mac, steps 1-3 are documented [here](http://jason.pureconcepts.net/2014/11/install-apache-php-mysql-mac-os-x-yosemite/) for Yosemite and [here](http://jason.pureconcepts.net/2012/10/install-apache-php-mysql-mac-os-x/) for previous versions.)
2. Set up the PHP plugin for Apache. Test it with (for example) the phpinfo() call.
3. In httpd.conf set the DocumentRoot and Directory settings to point to Ymap’s directory.
4. In php.ini, set the [date.timezone](http://php.net/manual/en/datetime.configuration.php#ini.date.timezone), otherwise there will be a lot of junk errors regarding it in Apache’s error log.
5. In Ymap’s directory, create a ‘users’ directory.
  1. Set the group of ‘users’ to _www (or whatever group Apache uses) with the command: ‘chown :_www users’.
  2. Add write permissions for the group with the command: ‘chmod g+w users’.
  3. Add your own user to the _www group with the command: ‘sudo dseditgroup -o edit -a your_username -t user _www’.
6. Similarly to the ‘users’ directory, set the group of the ‘bugtracker’ directory to _www and give it g+w permissions. Delete the bugs.txt file in that directory, if it exists.
7. Do the same for the ‘completion_times.log’ file in the root ymap directory.
8. Install the following software. Note that later you will need to reference them in the scripts (see the following point), so you may want to install them into a single directory (especially if you don't have root on the machine). Versions are important - other versions may have slightly different behavior that will fail at runtime.
  1. [bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) - 2.1.0
  2. [samtools](http://samtools.sourceforge.net) - 0.1.18
  3. [JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) - 7 (for GATK) and 6 (for FastQC and Picard tools)
  4. [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) - 0.10.1
    1. On Mac: note that the executable itself is under the /Contents/Resources/Java directory.
    2. On Mac: version 0.10.1 doesn’t have execute permissions on the fastqc executable, so make sure to chmod +x it.
  5. [GATK](https://www.broadinstitute.org/gatk/) - 2.8 - needs to be built from source (as old binaries are not available). Get the repo from github, check out the 2.8 tag, install ant, go to the GATK directory in the terminal, and run ‘ant clean dist’.
  6. [Picard tools](http://broadinstitute.github.io/picard/index.html) - 1.105 - needs to be built from source, AND requires Java 6. In the Picard directory, run: ant -Djava6.home=/System/Library/Java/JavaVirtualMachines/1.6.0.jdk/Contents/Home  -lib lib/ant package-commands
  7. [Seqtk](https://github.com/lh3/seqtk) - run ‘make’ in the source code directory.
  8. [Numpy](http://www.numpy.org) - 1.8.0
  9. [PyPy](http://pypy.org) - 2.5 - optional, if you want to use it make sure to set $python_exec in local_installed_programs.sh accordingly.
9. Update local_installed_programs.sh to point to the above software. Set $python_exec accordingly (if you don't have PyPy, set it to just 'python').
10. Make Apache’s environment’s PATH point to the executables from the above list (bowtie2, FastQC, samtools) as well as Matlab (it does not seem to add itself to the standard bin directories - its own bin directory is in /Applications/MATLAB_R2014b.app/bin/ or similar). On Mac, see [here](http://stackoverflow.com/questions/6833939/path-environment-variable-for-apache2-on-mac). Verify with phpinfo() that Apache’s PATH is correct.
11. Install a [reference genome](http://www.candidagenome.org/download/sequence/C_albicans_SC5314/Assembly21/current/C_albicans_SC5314_version_A21-s02-m09-r08_chromosomes.fasta.gz).
  1. Reference genomes should have the chromosomes marked (the linked file is Assembly 21 with the chromosomes marked). We currently don't support Assemblies that come with hapmaps, so Assembly 22 won't work.
  2. Deselect the mtDNA from the chromosomes to process, otherwise it will cause errors down the line.

Browse to [http://localhost/index.php](http://localhost/index.php) to use Ymap.