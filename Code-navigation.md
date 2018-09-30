Umbrella2 is currently composed of 3 parts:
* UmbrellaSharedBase, which contains core components of Umbrella2
* UmbrellaFitsIo, which contains the I/O support for FITS files
* UmbrellaEngine, which contains the functions and algorithms for detecting asteroids

UmbrellaEngine is furthermore split into several folders:
* DataStructures, containing useful data structures too complex to implement in-place
* DetectionAlgorithms, containing algorithms dealing with detections
* Filtering, containing filters for improving detection accuracy
* Geometry, containing useful math functions
* ImageAlgorithms, containing the algorithms for processing images

Particularly useful for understanding the function architecture of Umbrella2 better are the ParallelAlgorithmRunner class (particularly ParallelAlgorithmRunner.cs), UmbrellaSharedBase classes and FitsImage class (Image.cs).