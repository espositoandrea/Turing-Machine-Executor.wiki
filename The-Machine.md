# The Turing Machine<!-- omit in toc -->

## Table of Contents<!-- omit in toc -->

- [Formal Definition](#formal-definition)

## Formal Definition

One of the main classes of this app is the class `Machine`, that is the Turing Machine representation.

A Turing Machine _M_ is defined as a 7-tuple:

_M = (Q, S, &lambda;, I, &delta; q<sub>0</sub>, F)_

Where:

- _Q_ is a finite, non-empty set of *states*
- _S_ is a finite, non-empty set of *symbols* called *alphabet*
- _&lambda; &isin; S_ is the *blank* symbol of the alphabet
- _I = S &setminus; { &lambda; }_ is a subset of symbols that are allowed to appear in the input tape
- _&delta; = (Q &setminus; F) &times; S &#8603; Q &times; S &times; { L, R }_ is a partial function called the *transition function*, where _L_ is left shift, _R_ is right shift. If _&delta;_ is not defined on the current state and the current tape symbol, then the machine halts.
- _q<sub>0</sub> &isin; Q_ is the *initial state* of the machine
- _F &sube; Q_ is a non-empty subset of _Q_ that contains the *final states* of the machine: the initial tape is *accepted* by _M_ if it halts in a state of _F_.