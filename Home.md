# LabThings Scope

## Terminology

## Spec

### Architecture

* Based on the W3C Web of Things Architecture

* Specification will describe potentially common network topologies

* Specification will describe the functionality and relationships between _Things_, _Gateways_, and _Datastores_.

* Specification will describe options for protocols, including HTTP (REST-like), and WebSockets

### Thing Description

* Implementation of the W3C Thing Description (TD), and extends the Mozilla Web Thing Description

* Specification will detail which properties, actions, and events should be expected that are specific to LabThings

* Specification may detail additional TD elements for describing LabThings _Components_ and _Extensions_

### Data Model

* Specification will include additional schema `@context` specific to LabThings. This will introduce a vocabulary for common laboratory _Properties_, _Actions_, and _Events_.

## Framework

### [Python-LabThings](https://github.com/labthings/python-labthings)

* Flask-based framework to simplify converting instrument control code into LabThings-compatible connected devices

* Key focus on automatic documentation, and the _Extensions_ manager

### LabThings Gateway

* Graphical interface for monitoring and simple control of a connected lab

* Key focus on event-driven information, e.g. from instrument sensors, or data-acquisition events

### LabThings Datastore

* Large-storage fileserver (e.g. R-Pi + large HDD) which discovers and monitors any _Things_ on the local network

* Set up to automatically store all collected data from connected _Things_

* Options to store _Events_ emitted by connected _Things_

### Consumer/Client Libraries

* Python, Javascript, MatLab (etc.) client libraries for connecting to, and interacting with, _Things_
  * Intended to be the main point-of-entry for lab users scripting experiments

* Blockly-based graphical scripting application for visually developing automated lab experiments
  * Provides a simple subset of the consumer libraries, designed to "scratch the same itch" as environments like LabView
  * Generates valid Python code, which can then be used in more complex scripts later, if needed