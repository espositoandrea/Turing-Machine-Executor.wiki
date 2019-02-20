# The Turing Machine's Executor<!-- omit in toc -->

## Table of Contents<!-- omit in toc -->

- [Definition](#definition)

## Definition

A Turing Machine's Executor is an automaton (that may or may not be a machine) that, given an _input tape_, executes step by step the program of a Turing Machine. For this reason, an executor _E_ can be defined as a _pair_ _E=(M, I)_, where _M_ is a [Turing Machine](./The-Machine.md) and _I_ is a sequence of characters that are in the "input" alphabet of the machine _M_. 