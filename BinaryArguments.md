# Usage

    ./sa parameters
       -i <optional, value> : for denoting # outer iterations PER SA INSTANCE
       -j <optional, value> : for denoting 'j'*#nodes inner iterations
       -t <optional, value> : for denoting initial temperature
       -f <optional, str>   : for output filename
       -e <optional, float> : convergence epsilon
       -v <optional>        : Ben-amur flag
       -x <optional, int>   : simulated annealing instance index
       -p <required, string>: input placement board
       -d <optional, {0-3}> : debug verbosity
       -r <optional, {0-3}> : rotation
       EXAMPLE: ./sa -i 20000 -j 20 -t 1 -p input -f output