This .NET library offers Linear-Chain Conditional Random Fields implementations. Two flavors are provided: Abstract classes `LinearChainCRF<I, T>` and `ConstrainedLinearChainCRF<I, T>`. The `I` is the type of input, all of it, not an element of an input sequence. This is because the library's implementation can access at any time every part of `I` instances which need not even be sequences; they can be any kind of object. On the other hand, `T` is the type of the element of the output sequence.

In general, these implementations follow the notes of Charles Elkan's
["Log-Linear Models and Conditional Random Fields"](http://cseweb.ucsd.edu/~elkan/250B/loglinearCRFs.pdf)
with own corrections included, combined with forward and backward vectors scaling for better arithmetic 
robustness as described in Rabiner's 
["A tutorial on hidden markov models and selected apllications in speech recognition"]
(http://www.cs.cornell.edu/Courses/cs4758/2012sp/materials/hmm_paper_rabiner.pdf) with 
corrections provided by Rahimi's ["An Erratum 
for 'A Tutorial on Hidden Markov Models and Selected Applications in Speech Recognition'"](http://alumni.media.mit.edu/~rahimi/rabiner/rabiner-errata/rabiner-errata.html).
