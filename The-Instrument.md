``# UNDER CONSTRUCTION !! ``

# Table of Contents
1. [Introduction](#Introduction)
2. [Design](#Design)

# Introduction

The "Instrument" is a project to develop a Java based application system based on a general purpose Signal Processing engine. In the first instance this platform now provides a framework for the implementation of a Music Information Processing application. 

An Audio waveform data stream is fed in and analysed in multiple dimensions to extract useful feature data sets. A layered network of dynamic time based processing units derives, integrates and aggregates an internal data model of musical information, ("ToneMaps",) including Harmonic, Melodic and Rhythmic, time based data. A continuous pipeline follows this stream and uses the model to generate and synthesise Musical artefacts for output, storage and feedback. 

The overall design pattern of "perception, "thought" and "action" playfully models that of the "body/mind". 

The modular approach allows for the delivery of alternative client implementations on top of the core engine. These include; Desktop, (Java packaged as cross-platform installable,) Command line batch and Cloud service using AWS Lambda functions. For the latter case a separate project, (please see ,) provides a "React" based web app which can be used to access the "Instrument" Cloud Service on AWS.

# Design

## Summary

## Modules

Top level block diagram view of Subsystem modules:

![instrumentblocks drawio](https://user-images.githubusercontent.com/2285093/234254733-55b78d61-4775-4da7-9243-c2b86f83650b.png)

* Monitor
* Control
* Perception
* Cognition
* Actuation
* Workspace
* Store


## Process Flow

High level view of Process flow through System modules

![InstrumentSystemFlow drawio](https://user-images.githubusercontent.com/2285093/234255093-b384691c-bc0a-4bec-b3e5-9a1fe348c890.png)


* Monitor 
    * Visor
* Control
    * Coordinator
* Perception
    * Hearing
* Cognition
    * Cortex
* Actuation
    * Voice
* Workspace
    * Atlas
* Store

## Component Functions

Summary description of the function of the main components in each sub system module.

![InstrumentComponents drawio](https://user-images.githubusercontent.com/2285093/234255193-8721a643-b0fe-4e77-a650-b9459880ab8b.png)


* Hearing

File Audio Input 

Microphone Audio Input 

Audio Calibration

Audio Format Convert

Audio Input Stream

Audio Process Dispatcher

Audio Feature  Processor

Audio Feature Frames

Audio Event Source Processors


* Cortex


Control Layer

Weaver

Generator

Processor Cells


Input Layer

Source Input


Differention Layer

ConstantQ

Source Input

Beat Detect

YIN

Cepstrum

Percussion

FFT PitchDetect

MFCC

SpectralPeaks

SACF

Chroma

Peak Detect

HPS

Onset Detect


Integration Layer

Integrate


Derivatrion Layer

Notate


Synthesis Layer

Synthesis


Output Layer

Sink Output


* Workspace

Atlas

Instrument Session Manager

ToneMap

ToneTimeFrame

PitchSet

TimeSet

NoteListElement

ChordListElement

ChordNote

NoteTimbre

ToneSynthesiser

NoteTracker



* Actuation

Voice

MIDI Synthesis

Audio Synthesis

Audio ReSynthesis

MIDI File Write

Audio File Write

MIDI Multi Track Player

Audio Player


* Store

Configuration Files

Media Files

ObjectDB

