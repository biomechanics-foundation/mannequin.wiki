# Features and devopment

> **Warning**: WIP

This crate/project is currently in a very early state. This page documents what is already implements, which are the next immediate steps, and which features are desired in the future

## Current state and next steps

* [x] Data structures for depth-first traversal of tree structures with an accumulator (similar to `fold` for iterators). Basis for computing poses of joints. Agnostic of numerical frameworks and joint types (and the notion of kinematics as such).
* [ ] Support functions for mapping from (possibly flat) file formats to a tree structures.  
* [ ] light-weight abstraction layer for coordinate frame transformations
* [ ] Sequential pre-processing and (potentially) parallel computation.


## MVP

* [ ] Definition of a file format for kinematics (and dynamics) models
* [ ] File reader for file format
* [ ] Support of revolute joints (translational, and parametric, spatial curves to follow)
* [ ] Support of *one* method to describe coordinate transformations (e.g., translation + Euler)
* [ ] Efficient computation for poses of joints and local coordinate systems
* [ ] Internal using homogeneous ($4\times4$) matrices




## Long-term vision

* [ ] Support multiple (all common) methods to describe coordinate system transformations ([dual quaternions](https://en.wikipedia.org/wiki/Dual_quaternion), [Denavit Hartenberg](https://en.wikipedia.org/wiki/Denavit%E2%80%93Hartenberg_parameters) for robotics, etc.)
* [ ] Internally use the most efficient computation (probably dual quaternions)
* [ ] Enable as much parallel execution as possible with rayon