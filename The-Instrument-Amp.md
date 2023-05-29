# Table of Contents
1. [Introduction](#Introduction)
2. [Design](#Design)
3. [Components](#Components)
4. [Technology](#Technology)

# Introduction

The "Instrument Amp" is an extension to [The Instrument Project](https://github.com/jimomulloy/instrument/wiki/The-Instrument) with the aim of delivering some of that functionality as a web application backed by services on the cloud.

The server side functionality is implemented as an AWS Cloud based system within the [instrument-aws](https://github.com/jimomulloy/instrument/tree/main/instrument-aws) maven sub module of the **instrument** project.

The client side is built with the AWS Amplify services and provides a React Javascript based browser application that delivers Authenticated access to the backend system. ASW Amplify services include a Cognito based User registration and access control sub system. 

AWS Amplify with its "Console" also provides the basis for a CDN int delivery and int with GIthub to proc a simep lCD/CI build and deploy on comit piepline wht the AW ampi console dpeloy on build

The web app interacts with an AWS S3 object store which in turn genrt eventsd that trigger actions on a Lambda function that makes calls to the instrument core library functions. Input and output Media files are persisted on the S3 store.

Please refer to the project [Instrument Project README](https://github.com/jimomulloy/instrument#readme) and code for more details on technical aspects of the server side implementation. 

Please refer to the project [Instrument Project README](https://github.com/jimomulloy/instrument#readme) and code for more details on technical aspects of the web app implementation. 


# Design

## Summary

The overall design pattern of "perception, "thought" and "action" playfully models that of the elements of the "body/mind" as an organism. 

## Screen shots


![20230524_144242605](https://github.com/jimomulloy/instrument/assets/2285093/a47b47f2-2e88-419c-8966-ff578b85d427)


# Components

# Technology