# Introduction
This is a project about solving the [Dining Philosophers](https://en.wikipedia.org/wiki/Dining_philosophers_problem) problem in C.

## Tester
[![eval](https://img.shields.io/badge/github-eval-blue?logo=github&logoColor=%2324A1C1&labelColor=black)](https://github.com/Heixier/eval#philosophers)  
I have written a Bash [tester](https://raw.githubusercontent.com/Heixier/eval/refs/heads/main/projects/philo/philo_test.sh) for this project. This tester allows you to run through all the cases required for the evaluation with minimal performance overhead.

## Hardware
Keep in mind that this project is highly dependent on the physical hardware topology of your actual system. You can use `lscpu | awk '/^CPU\(s\):/ { print $2 }'` to quickly check how many threads you have.  
Personally, I recommend getting the model name directly with `lscpu | grep "Model name"` and reading [the documentation](https://www.intel.com/content/www/us/en/products/sku/134591/intel-core-i712700-processor-25m-cache-up-to-4-90-ghz/specifications.html) yourself.  
This allows you to know how many cores/threads you have. From 12th Gen onwards, Intel introduced something called "E-core"s. These are lower-performance efficiency cores that not only do not hyperthread but clock slower.  
It is useful to keep this in mind when calculating cores: not all cores are equal with a CPU topology like this!

## Target
The most difficult target in this project is running 200 philosophers at the same time, with a 10ms starvation buffer. I have used the odd-even solution here, optimised for minimal compute.  

Running gcc with the -O3 flag can increase performance even more, however I would recommend testing with -O2 as well, as I have found that it can provide more stability for some people.  
In my case, I have not used any optimisation flags in order to provide the maximum challenge.  

I have found my program able to consistently run 200 philosophers on our lab computer's 20 threads for over half an hour, though durations longer than that remain untested.  

One of the main limitations being our computer's automatic inactivity log out timing of 42 minutes, and the fact trying to use the computer in any way at all will disrupt the scheduler and significantly increase the risk of philosophers dying.  
In several attempts, moving the mouse was enough to instantly kill a philosopher.
