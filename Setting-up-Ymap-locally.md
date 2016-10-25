Ymap should work on any *nix environment. It may work on Windows, though it was not tested. The biggest problem seems to be samtools (which are no cross platform), but that perhaps can be [solved with Cygwin](http://azaleasays.com/2014/09/29/install-samtools-in-cygwin/).

1. Install and set up Apache. Run Apache with the basic configuration to make sure it works with [http://localhost/](http://localhost/). (On Mac, steps 1-3 are documented [here](http://jason.pureconcepts.net/2014/11/install-apache-php-mysql-mac-os-x-yosemite/) for Yosemite and [here](http://jason.pureconcepts.net/2012/10/install-apache-php-mysql-mac-os-x/) for previous versions.)
2. Set up the PHP plugin for Apache. Test it with (for example) the phpinfo() call. and install [php-GD](http://php.net/manual/en/image.installation.php)
3. In httpd.conf set the DocumentRoot and Directory settings to point to Ymap’s directory (or otherwise point to Ymap's folder, for example with virtual hosts).
4. In php.ini, set the [date.timezone](http://php.net/manual/en/datetime.configuration.php#ini.date.timezone), otherwise there will be a lot of junk errors regarding it in Apache’s error log.
5. In Ymap’s directory, create a ‘users’ directory.
  1. Add your own user to the _www group with the command: ‘sudo dseditgroup -o edit -a your_username -t user _www’.
  2. Set the group of ‘users’ to _www (or whatever group Apache uses) with the command: ‘chown :_www users’.
  3. Add write permissions for the group with the command: ‘chmod g+w users’.
  4. Optional - within 'users' there may be a special user, 'default', the data in which is shared among all other users. This is useful, for example, in setting up reference genomes for all system users. If you use this option, make sure it has the same permissions as the the 'users' parent folder.
6. Install the following software. Note that later you will need to reference them in the scripts (see the following point), so you may want to install them into a single directory (especially if you don't have root on the machine). Versions are important - other versions may have slightly different behavior that will fail at runtime.
  1. [bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) - [2.1.0](https://sourceforge.net/projects/bowtie-bio/files/bowtie2/2.1.0/)
  2. [samtools](http://samtools.sourceforge.net) - [1.3.1](https://sourceforge.net/projects/samtools/files/samtools/1.3.1/) (the linked file is a source distribution, needs to be compiled)
  3. [JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) - 7 (for GATK) and 6 (for FastQC and Picard tools)
  4. [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) - [0.10.1](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/fastqc_v0.10.1.dmg)
    1. On Mac: note that the executable itself is under the /Contents/Resources/Java directory.
    2. On Mac: version 0.10.1 doesn’t have execute permissions on the fastqc executable, so make sure to chmod +x it.
  5. [GATK](https://www.broadinstitute.org/gatk/) - 2.8 - needs to be built from source (as old binaries are not available). [Get the repo from github](https://github.com/broadgsa/gatk-protected/), check out the 2.8 tag ('git checkout 2.8'), install ant, go to the GATK directory in the terminal, and run 'ant clean dist'.
  6. [Picard tools](http://broadinstitute.github.io/picard/index.html) - 1.105 - needs to be built from source, AND requires Java 6. The same protocol as with GATK - [clone the repo](https://github.com/broadinstitute/picard), checkout tag 1.105. In the Picard directory, run (make sure to substitute 1.6 JDK folder with the appropriate folder on your machine): 'ant -Djava6.home=/Library/Java/JavaVirtualMachines/1.6.0.jdk/Contents/Home -lib lib/ant package-commands'
  7. [Seqtk](https://github.com/lh3/seqtk) - version hash 08b3625 - run ‘make’ in the source code directory.
  8. Python - 2.7. It is recommended to use a local Python installation, as Ymap requires numpy 1.8.0 (see below), which may clash with the system installation of Python. You can [get the source code](https://www.python.org/downloads/source/), and compile it locally (*without* running 'make install').
  9. [Numpy](http://www.numpy.org) - 1.8.0. Can be installed with pip: 'python -m pip install numpy==1.8.0'. Make sure to run the correct Python executable (if you decided to use a local Python installation in the previous step).
  10. [PyPy](http://pypy.org) - 2.5 (though later versions that implement Python 2.7 should work, too) - optional, will considerably speed up most Python scripts.
  11. Matlab - 2016a for optimal graphic output, earlier versions should work as well but might fail to generate good figures for genomes with high number of chromosomes (more then 14). An issue was observed on Mac where Apache required write permissions to /Users/user_that_runs_ymap/.matlab, so you may need to run 'chmod -R a+w' on it (or otherwise give Apache access).
  12. Make sure that all of the above executables can actually be executed by Apache. One way of doing this is to recursively set a+rx on the application folders (if you installed everything into a single folder, you can just run 'chmod -R a+rx path/to/software'). Apart from FastQC, PyPy was also known to exhibit permission issues on Mac.
7. Create [local_installed_programs.sh](https://github.com/berman-lab/ymap/wiki/local_installed_programs.sh) to point to the above software and add running privileges (chmod +x).
8. Create [config.sh](https://github.com/berman-lab/ymap/wiki/config.sh) for configuring Ymap and also give it running privileges.
9. Install a reference genome - for example, [the latest version](http://www.candidagenome.org/download/sequence/C_albicans_SC5314/Assembly21/current/C_albicans_SC5314_A21_current_chromosomes.fasta.gz) of Candida albicans, Assembly 21.
  1. Reference genomes should only contain one haplotype. While you can upload a FASTA with both haplotypes (as is the case with Assembly 22), make sure to deselect one of the haplotypes during the installation process.
  2. Deselect the mtDNA from the chromosomes to process (and other chromosomes of length <= 50,000), otherwise it will cause errors down the line.

Browse to [http://localhost/index.php](http://localhost/index.php) to use Ymap.