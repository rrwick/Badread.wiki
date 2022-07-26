## Table of contents

  * [File format](#file-format)
  * [How they are used](#how-they-are-used)
  * [Plots](#plots)



## File format

This directory contains the built-in error models that come with Badread. These files are sort of human readable (if you unzip them).

To understand their format, let's look at a single line from one:
```
ACAGTTG,0.670537;ACGGTTG,0.126679;ACCAGTTG,0.014125;ACGGATTG,0.011513;ACGGTG,0.010676;ACAGTTTG,0.009899;ACGTTG,0.008825;AGTTG,0.007245;ACGAGTTG,0.006659;ACGAAGTTG,0.004242;ACCGGTTG,0.003894;ACGATTG,0.003300;ACAGTTAG,0.003126;AGCAGTTG,0.002820;ACG,0.002501;ACAATTG,0.002446;ATTG,0.002382;ACAGTG,0.002357;ACGATTTG,0.002179;ACCCAGTTG,0.002111;ACGGATTTG,0.002094;ACGGTTTG,0.001945;ACAGGTTG,0.001920;ACGGTTAG,0.001907;AAGTTG,0.001898;ACGGATG,0.001886;
```

This line describes the _k_-mer ACAGTTG, and you can see it right at the start. What follows is the probability that this _k_-mer will be correctly sequenced: 67% in this case. Subsequent parts of the line show alternatives and their probabilities. I.e. if this _k_-mer is _not_ sequenced correctly, what form might it take and what are the chances of each?

Here is the information in tabular form:

| _k_-mer    | Probability | Notes                          |
| :--------- | ----------: | :----------------------------- |
| `ACAGTTG`  | 67.0537%    | correct (no errors)            |
| `ACGGTTG`  | 12.6679%    | most common alternative        |
| `ACCAGTTG` | 1.4125%     | second-most common alternative |
| `ACGGATTG` | 1.1513%     | third-most common alternative  |
| `ACGGTG`   | 1.0676%     | fourth-most common alternative |

...and so on.

You can think of each line as a [discrete random variable](https://en.wikipedia.org/wiki/Random_variable#Discrete_random_variable). The number of alternatives can be set when building an error model. I used 25 alternatives for these, so there are up to 26 values (when the correct _k_-mer is included). The probabilities should sum up to a value less than or equal to one (sums of less than one occur because the alternative list is truncated at 25).

These models can be built with any _k_-mer size, but I've used 7-mers for the ones included with Badread. That means that the files contain one line for each possible 7-mer (AAAAAAA to TTTTTTT), 16384 in total.



## How they are used

When Badread is generating a fake read, it follows this process:
* Choose a random _k_-mer in the sequence.
* Use that _k_-mer's description in the error model to draw a new _k_-mer. This may be the correct _k_-mer (matching the _k_-mer we started with) or an error-containing alternative.
* Replace the sequence's _k_-mer with the new _k_-mer.
* Repeat until the sequence's percent identity is low enough.

This stochastic approach has two deliberate consequences:
* The read accumulates errors in an uneven manner, with some parts of the read ending up with higher accuracy and other parts with lower accuracy.
* Since the correct _k_-mer is included in the random draw, some _k_-mers in the read are more likely to obtain errors than others.



## Plots

### Nanopore2018 model

Here is a violin plot of the first eight alternatives for each _k_-mer in the Nanopore2018 model. Each distribution contains 16384 points, and the dot shows an interesting _k_-mer: TCCCCCA.

<p align="center"><img src="https://github.com/rrwick/Badread/raw/main/images/error_models/nanopore.png" alt="Nanopore2018 error model" width="60%"></p>

TCCCCCA is a particular bad _k_-mer, as it has only a 7.4% chance of being correct. Its first alternative (TCCCCA, deletion of a C) is much more likely at 63.7%. However, from the distribution you can see that other _k_-mers have almost a 90% chance of being correct. This illustrates the problem of systematic error in Nanopore reads – it is better at sequencing some _k_-mers than others. Homopolymers (like in TCCCCCA) are a particular issue.


### PacBio2016 model

<p align="center"><img src="https://github.com/rrwick/Badread/raw/main/images/error_models/pacbio.png" alt="PacBio2016 error model" width="60%"></p>

The PacBio2016 model has smaller distributions. Most importantly, the correct _k_-mer distribution does not extend as low and the alternative _k_-mer distributions don't extend as high. PacBio sequencing also struggles with homopolymers (you can see that TCCCCCA still performs relatively poorly), but not as much as Nanopore.

This error model is closer to being random: where errors occur irrespective of their contextual sequence. Random errors are better because they are easy to correct with higher sequencing depth.


### Random model

Badread does _not_ contain a model file for random errors – it's not necessary, as Badread can easily produce random errors without a probabilistic model. But for the sake of comparison, I used Badread's random-error reads to generate an error model so I could make a plot like those above.

<p align="center"><img src="https://github.com/rrwick/Badread/raw/main/images/error_models/random.png" alt="Random error model" width="60%"></p>

Here, all _k_-mers (even a homopolymer like TCCCCCA) have about the same probability of being correct. This is an ideal situation for assembly, as no systematic errors will creep into the final consensus sequence.
