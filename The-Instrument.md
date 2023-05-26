# Table of Contents
1. [Introduction](#Introduction)
2. [Design](#Design)

# Introduction

The "Instrument" is a project to develop a Java based application system based on a general purpose Signal Processing engine. In the first instance this platform provides a framework for the implementation of a Music Information Processing application. 

The purpose of my doing this "side" project was to:
* Strengthen and update my core Java skills as a calling card to employers, (hopefully you!)
* Be a fun and playful creative exercise to provide really useful tools to support my hobby as an experimental musician and film artist as this gives me joy.
([Spotify](https://open.spotify.com/artist/0q6YXdTHAKSurxHEoAxbDm?si=alkeorFsRVSHRuE1dqLCqw) and [YouTube](https://www.youtube.com/channel/UCC1zuBMO0TDeicMlU1xzCZA))

The work is based on ideas and techniques that I have taken from the _many_ wonderful insights in the rich field of "MIR", (Music Information Retrieval,) research and practice. I have also derived and built on many examples of Java signal processing code from here on Github and beyond. Please see credits section below, but most of all I must credit "Meinard Muller" for his great and unique text book, "Fundamentals of Music processing" ([Amazon Books](https://www.amazon.co.uk/Fundamentals-Music-Processing-Algorithms-Applications/dp/3319357654/ref=sxts_rp_s_1_0?content-id=amzn1.sym.07198d44-a16f-4503-b71e-3f4c67470a0f%3Aamzn1.sym.07198d44-a16f-4503-b71e-3f4c67470a0f&crid=NBI9Y2UQQ7QS&cv_ct_cx=fundamentals+of+music+processing&keywords=fundamentals+of+music+processing&pd_rd_i=3319357654&pd_rd_r=24499a8c-5353-43e8-888c-b3085bd81b92&pd_rd_w=G3ide&pd_rd_wg=25G1C&pf_rd_p=07198d44-a16f-4503-b71e-3f4c67470a0f&pf_rd_r=1B9S6KSZG2MRASWSXJ6R&qid=1684838823&sbo=RZvfv%2F%2FHxDF%2BO5021pAnSA%3D%3D&sprefix=fundamentals+of+music+processing%2Caps%2C83&sr=1-1-1890b328-3a40-4864-baa0-a8eddba1bf6a)) and also the developers of the Java project, "Tarsos" which I have used as the core library for Java audio signal processing. ([Tarsos on Github](https://github.com/JorenSix/Tarsos))

# Design

## Summary

The overall design pattern of "perception, "thought" and "action" playfully models that of the elements of the "body/mind" as an organism. 

Signal input in the form of an Audio waveform based stream of data samples is read in and analysed in multiple dimensions to extract useful musical sound  related features. A layered network of dynamic time based processing units derives, integrates and aggregates an internal data model of musical information, including harmonic, melodic and rhythmic features. A continuous processing pipeline manages a stream of data and builds a complex model that is used to generate and synthesise Musical artefacts for output via sound playback, storage and even feedback into the system. 

A modular approach allows for the delivery of alternative client implementations on top of the core engine. These include; Desktop, (Java packaged as cross-platform installable on a PC,) Command line batch and Cloud service using AWS Lambda functions. For the latter case a separate project, (please see, [instrumentamper](https://www.instrumentamp.co.uk/)) provides a "React" based web app which can be used to access the "Instrument" Cloud Service on AWS and is suitable for use on a mobile phone or any browser.

All aspects of the system are fully configured with reusable and externalised key/value property files. The system can be monitored and controlled through a rich UI on the desktop or in a more simple, one-shot mode on command line or through the web app browser UI. 


## Screen shots

![image](https://github.com/jimomulloy/instrument/assets/2285093/f3bcebb5-c716-4650-8e9e-b50bcd42f917)

![20230524_144242605](https://github.com/jimomulloy/instrument/assets/2285093/a47b47f2-2e88-419c-8966-ff578b85d427)

## Modules

### Top level block diagram view of Subsystem modules:

![instrumentblocks drawio](https://user-images.githubusercontent.com/2285093/234254733-55b78d61-4775-4da7-9243-c2b86f83650b.png)

### Instrument
package: **jomu.instrument**

Main application container, and root launch and lifecycle control.

**Organ** API - Common base API for the organisation of system modules, composed as a hierarchy of interacting Component parts sharing a coordinated lifecycle. The **instrument** is built as a **Body** of **Organs**s.

**Instrument** component - Main root container and lifecycle manager.

Manages lifecycle of: 
* **Controller**
* **Storage**
* **Workspace**
* **Console**
* **Coordinator**

### Monitor
package: **jomu.instrument.monitor**

User interface for monitoring and application control functions.

**Console** component manages lifecyle of:

* **Visor** API defines user interface.

### Control
package: **jomu.instrument.control**

System Configuration control and process coordination functions.

**Controller** API manages lifecycle of:

* **ParameterManager**

**Coordinator** API manages lifecycle of:

* **Cortex**
* **Hearing**
* **Voice**

### Perception
package: **jomu.instrument.perception**

Input and pre-processing of external signal sources, including;

**Hearing** component processes Audio signals as sampled sound wave form data from file or microphone source.

### Cognition
package: **jomu.instrument.cognition**

Internal data processing.

Dynamic multi-layer network of Processing Cells.

**Cortex** component manages lifecyle of the complex data model processing network composed of **NuCell** components.

Each **Cell** contains a specialised instance of a **Processor** that acts on the items in the data stream, including layers of Cells specific to the processing of Audio data streams.

Processors update internal data model state through the **Workspace** API.

### Actuation
package: **jomu.instrument.actuation**

Pre processing and output from the results of the internal data processing.

**Voice** component processes internal data model and produces Audio and Midi output through sound players and as file. 

### Workspace
package: **jomu.instrument.workspace**

Data model for processed data.

**Atlas** component contains collections of **ToneMap** components that encapsulate dimensions of data from the processing streams.

**InstrumentSessionManager** component contains status information for the current user session and processing runs.

### Store
package: **jomu.instrument.storage**

Data store for managing persistence of processed data.

**Storage** component manages:

* **ObectStore**
* **FrameStore**
* **InstrumentStoreService**


### Instrument Application System - Maven modules as implemented:

![InstrumentModules drawio](https://github.com/jimomulloy/instrument/assets/2285093/3d9f97e6-cdbb-43bd-bb34-b0564e4d568d)

* instrument : Parent module
* instrument-core : Core signal processing framework and functionality (as per design above.)
* instrument-desktop : PC Java Desktop implementation of instrument API including Swing UI, MicroStream DB and local file store.
* instrument-cmd : Simple implementation of instrument API for command line operation.
* instrument-st : System tests for Core Instrument funtions.
* instrument-aws : AWS based Cloud Services parent module.
* instrument-s3handler : AWS Cloud Services implementation of instrument API including Lambda functions and S3 store.
* instrument-s3handler-cdk : AWS Cloud Services "CDK" infrastructure-as-code implementation of deployable AWS service components.
* instrument-s3handler-st : System tests for AWS Cloud Services implementation of instrument API.


## Process Flow

High level view of Process flow through System modules

![InstrumentSystemFlow drawio](https://user-images.githubusercontent.com/2285093/234255093-b384691c-bc0a-4bec-b3e5-9a1fe348c890.png)

Audio Stream Processing Pipeline

![InstrumentProcessingPipeline2 drawio](https://github.com/jimomulloy/instrument/assets/2285093/8de14388-0631-4fac-bc79-68a574145fb1)


### Monitor 
Contains components for managing User Interaction.

#### Visor
API for components to implement various forms of UI.
For example implementation using Java SWING for Desktop application.

Functions include:
* Display various graphical Views of internal data from Workspace objects.
* Provide controls to operate the system, e.g. load audio files,
* Set values for system Configuration parameters.

Flow:
Provides controls to initiate Audio processing flow through the Coordinator API

### Controller
Contains components for managing and configuring system state.

#### Cooordinator
Component coordinates central processing actions 

Functions include:
* Initialise Audio processing sub systems
* Set values for System Configuration parameters.

Flow:
Start Audio processing stream through **Hearing** component 

### Perception
Contains components for handling external system signal input and pre-processing.

#### Hearing
Component manages input processing of Audio data.

Functions include:
* Accept request to start processing an Audio data source.
* Accept stream from Microphone or File. 
* Create a new **AudioStream** object to encapsulate processing functions for a given **streamId**.
* Set up an **AudioFeatureProcessor** and add to **AudioDispatcher**. 
* Start the **AudioStream** process.

**AudioFeatureProcessor** handles streamed Audio data from the input and derives a diverse set of useful Audio **features** from a collection of **AudioEventSource** objects.

Features are sliced up and grouped over a given incremental 100ms time **frame** in a sequence of **AudioEventFeatures**, by **sequence** number.
For each such **frame** a signal is sent to the **Source** cell at the head of the processing network managed by the **Cortex** sub system with the **Cognition** module. The time frame increment is configurable but 100ms is a reasonable compromise to provide resolution and response requre by the across the system
. 


### Cognition
Contains components for handling internal data processing and the transformation of input to output.

#### Cortex
Manages a network of **Cell** components.  for handling external system signal input and pre-processing.

Functions include:
* Initially uses **Weaver** component to build the processing network by connecting together a collection of **Cell**s, each associated with a specific type of **Processor**. **Cell**s instances created using **Generator** component.
* **Cell**s can be connect together from input to output in a many-to-many relationship.
* The network is composed of layers within which are groups of **Cell**s so allowing for a series of parallel and sequential processing events on data frames in the current, ongoing stream sequence from input **Source** to output **Sink**.
* Each processor **Cell** accepts input on an asynchronous queue and processes data frame on its own dedicated **Thread**.
* **AudioEventFeatures** for each **sequence** feed into the processes that gradually and in cooperation with each other, build a data model in the **Workspace**
* Within the **Workspace**, many varieties of **ToneMap**s and other data items are generated to contain data as calculated by the processors.
* Useful musical information is created by **deriving**, **integrating** and **synthesising** Musical information relating to 12 tone Pitch, Note, Tone, Rhythm, Chords, Beats and so on.
* A final **Sink** process sends a signal for each incoming frame stream **sequence** to the **Voice** component for subsequent output processing.

### Actuation
Contains components for handling output data processing depending on the forms of action as configured.

#### Voice
Component to manage Audio data output processing functions.

Functions include:
* Manage **MIDI** and **Audio** Wave Players.
* Accept data frames from the **Cortex** **Sink** cell and generate MIDI data based on musical information in the **Workspace** data model for the given stream sequence data frame.
* MIDI sub systems configured the **ParameterManager** including instrument channels, volume, beat timing and so on.
* Write MIDI tracks to files on file system as configured.

### Workspace
Contains components for managing internal data model.
  
#### Atlas

* Contains a **Map** of **ToneMap**s 
* **ToneMap**s contain **ToneTimeFrames**s that contain **ToneMapElement**s and other items that encapsulate useful Musical information as extracted for each Audio stream by the ongoing processes in the **Cortex**  
* Contains a **Map** of **ToneMap**s 

#### InstrumentSessionManager

* Component that contains status information for the current user session and processing runs.


### Store
Contains components for managing access to persistent storage of data across the system.

#### ObjectStorage
API for components to implement various forms of persistent file data storage.
For example, the implementation using local file system and MicroStream IO Desktop application.
Or the implemention using S3 object store for the AWS Cloud service version.

#### InstrumentStoreService
API for components to implement various forms of persistent model data storage.
For example, the implementation using local file system and MicroStream IO Desktop application.


# Component Functions

Summary description of the function of the main components in each sub system module.

![InstrumentComponents drawio](https://user-images.githubusercontent.com/2285093/234255193-8721a643-b0fe-4e77-a650-b9459880ab8b.png)


## Hearing

* File Audio Input 

* Microphone Audio Input 

* Audio Calibration

* Audio Format Convert

* Audio Input Stream

* Audio Process Dispatcher

* Audio Feature  Processor

* Audio Feature Frames

* Audio Event Source Processors


## Cortex

The Cortex manages a network of **Cell** components each with an associated **Processor**.

### Control Layer

* **Weaver**.

Binds together the Cortex Cell processing network. 
Cells chained together via **Dendrite** input and **Axon** output connectors to form layered groups of linked Cell processing units.

* **Generator**.

Used by **Weaver** to build specific instances of **Processor**s to bind to given **Cell**s as defined by the **CellType**.  

* **Cell**

A Cell is the basic abstract holder for processing unit functions within the Cortex network. It is defined by a **CellType** and provides a lifecycle API.

* **NuCell**

A NuCell extends the basic **Cell** class and functions as a general node within the Cortex network by managing links between upstream and downstream nodes. The API is modelled as a simple "Neuron" like structure with a set of **Dendrite**s for input and an **Axon** for output connections. Each cell has its own **BlockingQueue** to receive incoming signals. When a sufficient signal threshold rule is received then the associated **Processor** function  is invoked. The **Processor** takes a message off the queue containing **StreamId** and frame **Sequence Number** which are used to act on the parts of the **Workspace** data model. As a result of processing some new frames of data are generated for subsequent processing further downstream. The idea of the **NUCell** component comes from both the concepts of a **[Perceptron](https://en.wikipedia.org/wiki/Perceptron)** and that of a **UGen**, the latter being common in audio signal processing applications, (e.g. as described in this project [Beads](http://www.beadsproject.net/).)


* **Cell Processors**

A set of various Cell Processors extend the **ProcessorCommon** base class and provide specific processing function, some of which are described by the components below. 

This diagram illustrates the **NuCell** scheme:

![InstrumentNuCell drawio](https://github.com/jimomulloy/instrument/assets/2285093/7c908f8c-8512-4418-b9d7-f4e328601433)


### Input Layer

* Source Input

A cortex cell **Processor** that accepts the initial trigger signal from the **Hearing** **AudioFeatureProcessor**. This signal contains the **StreamId** and **Sequence Number** that indicates that a new set of **AudioEventFeatures** are ready for processing by the Cortex network. The processor acts as bridge and passes the signal on to the next **Differentiation** layer in the network.


### Differentiation Layer

* ConstantQ

A cortex cell **Processor** that creates a specific **ToneMap** frame using data from the **ConstantQFeatures** as extracted from the Audio stream. The Constant Q transform function is provided by the **[Tarsos](https://github.com/JorenSix/Tarsos)** DSP library. Constant Q provides a good basis for deriving musically relevant 12 tone pitched data from the sampled audio data source with the time frame scale as defaulting to 100ms. [ConstantQ](http://academics.wellesley.edu/Physics/brown/pubs/cq1stPaper.pdf)

The **Processor** further applies many, optional filters as defined by the system configuration, including:

Envelope Whitening, Harmonic Overtone filtering, Pitch Semitone Sharpening,  Amplitude (Compression, Squaring, Low Thresholding, Scaling, Adaptive Whitening and Decibel Scaling.)


* FFT PitchDetect

* YIN

A cortex cell **Processor** that creates a specific **ToneMap** frame using data from the **YINFeatures** as extracted from the Audio stream. These features are derived from a data source that uses the **YIN** pitch detection algorithm with a **PitchProcessor** as provided by the **[Tarsos](https://github.com/JorenSix/Tarsos)** DSP library. The YIN algorithm aims to derive a single dominant pitch which may be of use in some cases - [YIN](http://miracle.otago.ac.nz/postgrads/tartini/papers/A_Smarter_Way_to_Find_Pitch.pdf)

The **Processor** (and others below,) further applies a pitch detection algorithm, as yet far from complete, if partially based on great work of A. Klappuri ([A. P. Klapuri, “Multiple fundamental frequency estimation based on harmonicity and spectral smoothness,”](https://www.ee.columbia.edu/~dpwe/papers/Klap03-multif0.pdf)

* SpectralPeaks


* SACF


* Cepstrum

A cortex cell **Processor** that creates a specific **ToneMap** frame using data from the **CepstrumFeatures** as extracted from the Audio stream. These features are derived from a data source that uses a custom **Autocorrelation** algorithm. [CEPSTRUM] (https://en.wikipedia.org/wiki/Cepstrum), [Autocorrelation](http://www.apsipa.org/proceedings_2010/pdf/APSIPA103.pdf) (https://en.wikipedia.org/wiki/Cepstrum)

* MFCC

A cortex cell **Processor** that creates a specific **ToneMap** frame using data from the **MFCCFeatures** (Mel-frequency cepstral coefficients,) as extracted from the Audio stream. These features are derived from a data source that uses a custom **Autocorrelation** algorithm. [MFCC](https://en.wikipedia.org/wiki/Mel-frequency_cepstrum)


* Beat Detect

A cortex cell **Processor** that creates a specific **ToneMap** frame using data from the **BeatFeatures** as extracted from the Audio stream. These features are derived from a data source that uses the **ComplexOnsetDetector** as provided by the **[Tarsos](https://github.com/JorenSix/Tarsos)** DSP library. 

* Percussion

A cortex cell **Processor** that creates a specific **ToneMap** frame using data from the **PercussionFeatures** as extracted from the Audio stream. These features are derived from a data source that uses the **ComplexOnsetDetector** as provided by the **[Tarsos](https://github.com/JorenSix/Tarsos)** DSP library. 


* Chroma

* Peak Detect

* HPS

* Onset Detect


### Integration Layer

* Integrate


### Derivation Layer

* Notate


### Synthesis Layer

* Synthesis


### Output Layer

* Sink Output


## * Workspace

![InstrumentWorkspaceModel drawio (1)](https://github.com/jimomulloy/instrument/assets/2285093/15030f05-7dcd-4bf6-863d-10fa979c3296)


* Atlas

* Instrument Session Manager

* ToneMap

* ToneTimeFrame

* PitchSet

* TimeSet

* NoteListElement

* ChordListElement

* ChordNote

* NoteTimbre

* ToneSynthesiser

* NoteTracker


### Voice

* MIDI Synthesis

* Audio Synthesis

* Audio ReSynthesis

* MIDI File Write

* Audio File Write

* MIDI Multi Track Player

* Audio Player


### Store

* Configuration Parameter Files

* Media Files

* ObjectDB

