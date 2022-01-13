# Basis Set

## Overview 

The Schrödinger class is implemented in the basisSet.py file, and the class is named basisSet. The class essentially acts as a container object for an individual basis function object. The class takes in a basis function class along with a size for the basis sets and creates the desired number of copies of the basis function to create the basis set of the desired size. 

## Import

<code>from basisSet import basisSet</code> 
Or 
<code>from basisSet import *</code>

## Methods
<ul>
    <li>Instantiation: basisSetInstance = basisSet(<i>diatomicConstants</i>, <i>basisFunctionClass</i>, <i>size</i>)</li>
    <ul>
        <li><i>diatomicConstants</i>: Diatomic Constants Object</li>
        <li><i>basisFunctionClass</i>: Basis Function Concrete Class Reference</li>
        <li><i>size</i>: Integer for the desired size of the basis set. (Optional, default value is 10)</li>
        <li>Returns a new instance of the basisSet class.</li>
    </ul><br>
    <li>basisSetInstance.value(<i>n</i>, <i>r</i>)</li>
    <ul>
        <li><i>n</i> Refers to the nth basis function in the basis set whose value is to be computed. n ranges between 0 and the size of the set - 1.</li>
        <li><i>r</i>: Refers to the bond distance in angstroms at which the nth basis function is to be evaluated.</li>
        <li>Returns the value of the nth basis function at position r in units of inverse square root of angstrom.</li>
    </ul><br>
    <li>basisSetInstance.getBasisSet()</li>
    <ul>
        <li>Returns a list containing of the basis functions in the basisSet.</li>
    </ul><br>
    <li>basisSetInstance.getBasisFunction(<i>n</i>)</li>
    <ul>
        <li><i>n</i>: Refers to the nth wavefunction in the basis set to return. Value ranges between 0 and the basis size - 1.</li>
        <li>Returns a reference to the nth wavefunction in the basis set.</li>
    </ul>
    <li>basisSetInstance.__iter__()</li>
    <ul>
         <li>Allows a basis set object to be iterated over in a for loop. Ex: <code>for basisFunction in basisSetInstance </code></li>
         <li>The _iterator class definition and the __next__() method are used as support code for the iteration functionality.</li>
    </ul><br>
    <li>basisSetInstance.__len__()</li>
    <ul>
        <li>Allows the bulitin len function in Python to be used on a basis set object to get its size.</li>
    </ul><br>
    <li>__getitem__(<i>key</i>)</li>
    <ul>
        <li><i>key</i>: Represents the nth wavefunction in the basis set to return. Ranges between 0 and the size of the basis set - 1.</li>
        <li>Allows basis set object to be indexed akin to a list, retrieving the specified wavefunction from the basis set.</li>
    </ul><br>
</ul>

## Public Variables
<ul>
    <li>basisSetInstance.basisFunctionClass: Reference to the basis function class used to build the basis set.</li>
    <li>basisSetInstance.size: Size of the basis function.</li>
    <li>basisSetInstance.basisFunctions: List of the basis functions in the basis set.</li>
    <li>basisSetInstance.diatomicConstants: Diatomic constants dictionary.</li>
</ul>

## Parent Classes
<ul>
    <li>None</li>
</ul>