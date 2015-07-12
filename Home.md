Welcome to the SplAdder wiki. Here you will learn more about the details of the SplAdder pipeline, how to apply it to your data, how to choose parameters well suited for the kind of question you would like to answer, or how to use and visualize the output data. SplAdder is a work in progress and currently in alpha state. However, it has been used and tested in various research projects of varying scale, ranging from a few samples of A. thaliana to thousands of human samples. 

This wiki will hopefully accumulate more and more content over time. If you have specific questions, suggestions or any other kind of feedback, please send me an e-mail or use the [Issue tracker][issues] to contact me. 
**This wiki is currently built up - several links might not be operational yet. However, this should change over the next days / weeks. Please check back to find more complete content in the future.**

## The SplAdder Pipeline

SplAdder can be divided into three major parts:

* [[Augmentation Phase]] - Annotation augmentation with evidence from provided RNA-Seq alignments.
* [[Event Detection Phase]] - Alternative event detection and quantification based on augmented splicing graphs built during the previous phase.
* [[Result Inspection Phase]] - Further inspection of the detected and quantified alternative splicing events through visualization and/or differential analysis

Each of these three phases requires the previous phases to be completed. Details about each phase are described on the respective wiki pages linked in the list above.

## SplAdder Tutorial

The tutorial pages are small walk-through examples on how to apply SplAdder in some typical use cases. If tutorials built upon each other this is reflected in their numbering. Roman numbers identify independent tutorials whereas letters show an ordering amongst tutorials having the same number.

* [[1a - Getting Started | Tutorial Getting Started]]
* [[1b - Augment Annotation | Tutorial Augment Annotation]]
* [[1c - Event Detection | Tutorial Event Detection]]

[issues]: https://github.com/ratschlab/spladder/issues
