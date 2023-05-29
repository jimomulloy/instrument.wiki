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
The AWS Amplify Console "Hosting" is also used to configure CloudFront CDN and Route53 internet domain registration and web content delivery.

The web app interacts with an AWS S3 object store which in turn generates event that trigger actions on a Lambda function that makes calls into the **instrument** core library functions. Input and output Media files are persisted on the S3 store.

Please refer to the project [Instrument Project README](https://github.com/jimomulloy/instrument#readme) and code for more details on technical aspects of the server side implementation. 

Please refer to the project [Instrument Amp Project README](https://github.com/jimomulloy/instrumentamper#readme) and code for more details on technical aspects of the web app implementation. 


# Design

## Summary

For more details on design of the Audio processing functiolality please see [The Instrument Design](https://github.com/jimomulloy/instrument/wiki/The-Instrument#design)

The following diagram illustrates the Architecture of the AWS Cloud services based components.


![InstrumentAmpAWS drawio](https://github.com/jimomulloy/instrument/assets/2285093/0998acaf-49d6-4106-a982-72c45263a3d8)



## Screen shots

The following screenshots show an example of the "mobile" format **Instrument Amp** web page. 

![image](https://github.com/jimomulloy/instrument/assets/2285093/9bebd9d0-df71-4bad-a963-ec13cedd4e6d)

![instamp1](https://github.com/jimomulloy/instrument/assets/2285093/cbf57f81-4025-4d4a-9f8a-44318e9be82d)
![instamp2](https://github.com/jimomulloy/instrument/assets/2285093/9286289c-7b56-4a98-a7ec-f14d03e33fc9)
![instamp3](https://github.com/jimomulloy/instrument/assets/2285093/a1f9cd7d-3e66-4faa-a8cd-0386e73bdce8)

The following screenshot shows an example view of some of the Media files within the **Instrument Amp**'s AWS S3 store.

![image](https://github.com/jimomulloy/instrument/assets/2285093/c33703d8-736c-40f6-9910-ec4cd9d012d1)

The following screenshot shows an example view of some of the AWS Amplify Console CD status for the **Instrument Amp** project.

![image](https://github.com/jimomulloy/instrument/assets/2285093/65056521-e467-4815-8159-9a1e0201e8d9)



## Example WAV to MIDI transformations

Input: **Bird Song WAV file**

https://github.com/jimomulloy/instrument/assets/2285093/8a473a45-1dbe-4854-a305-d638e797caf4


Output: **MIDI Voice Tracks**

https://github.com/jimomulloy/instrument/assets/2285093/7631fe3f-7032-48d7-aafa-5409009008a3

Output: **MIDI Ensemble Tracks**

https://github.com/jimomulloy/instrument/assets/2285093/f3b4b8e7-766d-459b-b20c-5d07fc904e8c



# Components

# Technology