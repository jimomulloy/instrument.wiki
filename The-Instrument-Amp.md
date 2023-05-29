# Table of Contents
1. [Introduction](#Introduction)
2. [Design](#Design)
3. [Components](#Components)
4. [Technology](#Technology)

# Introduction

The "Instrument Amp" is an extension of the [The Instrument Project](https://github.com/jimomulloy/instrument/wiki/The-Instrument) and aims to deliver some of that Audio processing functionality to internet users as a web application backed by services on the cloud.

The server side functionality is implemented as an AWS Cloud based system within the [instrument-aws](https://github.com/jimomulloy/instrument/tree/main/instrument-aws) maven sub module of the **instrument** project.

An additional github project, [instrumentamper](https://github.com/jimomulloy/instrumentamper) provides the client side web app. This is implemented as an AWS Amplify based React Javascript web browser application to deliver Authenticated access to the backend system. AWS Amplify services include a Cognito based User registration and access control sub system. 

The AWS Amplify **Console** is used to configure a simple CI/CD process to trigger a build and deploy pipeline on Github project main branch commit.
The Console is also used to configure CDN and Route53 internet domain resistration and web content delivery.

The web app interacts with an AWS S3 object store which in turn generates event that trigger actions on a Lambda function that makes calls into the **instrument** core library functions. Input and output Media files are persisted on the S3 store.

Please refer to the project [Instrument Project README](https://github.com/jimomulloy/instrument#readme) and code for more details on technical aspects of the server side implementation. 

Please refer to the project [Instrument Amp Project README](https://github.com/jimomulloy/instrumentamper#readme) and code for more details on technical aspects of the web app implementation. 


# Design

## Summary

The overall design pattern of "perception, "thought" and "action" playfully models that of the elements of the "body/mind" as an organism. 

## Screen shots


![20230524_144242605](https://github.com/jimomulloy/instrument/assets/2285093/a47b47f2-2e88-419c-8966-ff578b85d427)


# Components

# Technology