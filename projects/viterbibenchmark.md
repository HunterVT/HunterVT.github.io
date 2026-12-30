---
layout: project
type: project
image: img/reu-protein.png
title: "Benchmarking Viterbi Decoding for CpG Island Detection "
date: 2026-12-18
published: true
labels:
  - Bash
  - C++
  - Benchmarking
summary: "Implemented and Benchmarked Several Variations of Viterbi Decoding on Varying Sequence Lengths"
---

The paper for this project can be found <a href="../pdf/viterbibenchmark.pdf">here</a>. The GitHub repo for this project is 
<a href="https://github.com/HunterVT/691G-Project">here</a>.

## Abstract
Hidden Markov Models (HMMs) and Viterbi decoding provide a probabilistic modeling approach to CpG island detection. However, conventional Viterbi decoding implementations suffer from numerical underflow and high memory use when decoding large DNA sequences. This project benchmarks three Viterbi implementations using probability-space, log-space, and Just-In-Time (JIT) across three floating-point data types and three memory storage strategies. Experiments were conducted using synthetic sequences and an empirical HMM trained on chromosome 12 and evaluated on chromosome 20 of the human reference genome. Results demonstrate probability-space decoding experiences underflow earlier in a sequence with a less precide data type, while log-space and JIT scaling improve numerical stability. JIT scaling maintained agreement with higher-precision implementation predictions and checkpointing substantially reduced memory consumption. These findings provide a perspective on the importance of floating-point precision, storage strategies, and calculation types when performing Viterbi decoding.

## Motivation
This project was for ICS691G - Special Topics in Computation Genomics. We were tasked to use the concepts we learned in class for a final project. We learned about Hidden Markov Models and Viterbi Decoding, so I decided to undertake a project to examine different storage and speedup strategies for Viterbi decoding, as well as numerical stability. For a real biological application of this project, I chose identifying CpG sites, as Viterbi decoding is a classical, probabilistic method of identifying them. 

## Takeaways
This project taught me a lot about biology, and trade-offs sometimes being necessary between runtime and memory use. In addition, this project improved my skills with C++, and provided insight on how to run good benchmarks. 