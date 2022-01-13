# Basis Function
 
## Overview

The basis function class is implemented in the waveFunction.py file, and the class is named basis function. This abstract class provides an interface for programmers to define their own basis functions that integrate cleanly into the package's framework. The abstract class provides a <code>__init__</code> method that is provided with diatomicConstants, and the wavenumber as default parameters.

## Import

<code>from basisFunction import basisFunction</code> 
Or 
<code>from basisFunction import *</code>

## Methods
<ul>
    <li>Instantiation: basisFunction = concreteBasisFunction(<i>diatomicConstants</i>, <i>n</i>)</li>
    <ul>
        <li><i>diatomicConstants</i>: Diatomic Constants Object</li>
        <li><i>n</i>: Wavefunction Energy Level Number</li>
        <li>Returns a new instance of the concrete basis function class.</li>
        <li>Is an abstract method and must be overridden in all child classes.</li>
        <li>Constructor for the a basis function object.</li>
    </ul><br>
    <li>basisFunction.value(<i>r</i>)</li>
    <ul>
        <li><i>r</i>: Refers to the bond distance of the diatomic in angstroms for which the basis function value should be returned.</li>
        <li>Returns the value of the basis function in units of inverse square root of angstrom.</li>
        <li>Is an abstract method and must be overridden by the child class.</li>
    </ul><br>
    <li>basisFunction.squaredValue(<i>r</i>)</li>
    <ul>
        <li><i>r</i>: Refers to the bond distance of the diatomic in angstroms for which the squared basis function value should be returned.</li>
        <li>Returns the squared value of the wave function in units of inverse angstrom.</li>
    </ul><br>
    <li>basisFunction.__call__(<i>r</i>)</li>
    <ul>
        <li><i>r</i> Refers to the bond distance of the diatomic in angstroms for which the basis function value should be returned.</li>
        <li>Returns the value of the basis function in units of inverse square root of angstrom.</li>
        <li>Allows the wavefunction object to be directly evaluated. As an example: <code>concreteBasisFunction(2.2)</code> is equivalent to 
<code>concreteBasisFunction.value(2.2)</code>.</li>
    </ul>
</ul>

## Public Variables
<ul>
    <li>concreteBasisFunction.functionName: A string of the function such as "Guassian Basis Function". Should be set in the <code>__init__</code> method.</li>
</ul>

## Parent Classes
<ul>
    <li>Graphable</li>
    <ul>
        <li>concreteWaveFunction.graph() will generate a graph of this object.</li>
    </ul>
</ul>