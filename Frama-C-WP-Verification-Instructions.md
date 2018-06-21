**In progress...**

* Install Frama-C v17.0 Chlorine and WP by following the instructions [here](https://frama-c.com/install-chlorine-20180501.html)
    * We do **not** ensure verification is possible with other versions of Frama-C and WP
* `cd` into the `GraphBLAS-wp/Verification` directory of your cloned version of the [graphblas-verif](https://github.com/jennalwise/graphblas-verif) repository
* Run the following command to verify the file of your choice with WP
    * _command coming soon_<!--`frama-c -cpp-extra-args="-I../Include -I../Source" -wp <filename>`-->
    * Files that can be verified:
        * bfs5m.c
        * bfs6.c

<!--* Run the env.sh bash script to set the CPATH environment variable of the shell
    * To run the env.sh bash script do the following:
      ```
      . env.sh            # the . ensures the bash script is executed in the current shell instead of a temp shell
      ```
    * Note: Windows users need the ability to run bash scripts; Windows 10 includes a full-fledged Ubuntu Linux Bash Shell that may be used-->
