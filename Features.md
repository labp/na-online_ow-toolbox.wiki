# Features

* Data Acquisition
    - Client for [FieldTrip Buffer](http://fieldtrip.fcdonders.nl/development/realtime)
    - Client for [MNE Real-time Streaming](https://github.com/mne-tools/mne-cpp)
    - Physical link to a Neuromag Vectorview System for real-time processing
    - Reader for Functional Image File Format (FIFF)
* Pre-Processsing (Real-time)
    - FIR Filter
    - Alignment for EEG sensor positions and Leadfield Interpolation
    - Epoch Separation
    - Epoch Rejection (under development)
    - Epoch Averaging
* Analysis (Real-time)
    - Source Imaging: Reconstruction of Distributed Sources
* Other
    - Graphical Setup of a Signal Processing Chain
    - Save/Load a Signal Processing Chain/Measurement Setup
    - NVIDIA CUDA support for FIR Filter and Source Imaging
    - ... and all modules of [OpenWalnut](http://www.openwalnut.org)