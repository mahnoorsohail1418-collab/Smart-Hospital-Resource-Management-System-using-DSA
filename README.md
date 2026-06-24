# Hospital Management System Using Data Structures and Algorithms

## Overview

This project is a Smart Hospital Resource Management System developed in C. The system simulates real-world hospital operations by managing patient admissions, resource allocation, emergency handling, and hospital load balancing.

The project applies multiple Data Structures and Algorithms (DSA) concepts including Graphs, Dijkstra's Algorithm, Binary Search Trees (BST), Queues, Linked Lists, and Multithreading to create an efficient healthcare management simulation.

## Features

### Patient Management

* Add new patients with severity levels
* Priority-based patient queue
* Automatic patient condition escalation based on waiting time
* Patient discharge system

### Hospital Resource Management

* ICU bed tracking
* Ventilator management
* Doctor availability monitoring
* Resource replenishment system

### Smart Hospital Selection

* Uses Dijkstra's Algorithm to find the most suitable hospital
* Considers:

  * Distance between hospitals
  * ICU bed availability
  * Ventilator availability
  * Doctor availability

### Emergency Handling

* Emergency surge simulation
* Critical patients receive priority treatment
* Emergency bypass tracking

### Load Balancing

* Automatic patient transfer between hospitals
* Fair resource distribution
* Hospital utilization monitoring

### Data Structures Used

* Graph (Hospital Network)
* Queue (Patient Waiting Queue)
* Linked List (Hospital Patient Records)
* Binary Search Tree (Patient History)
* Arrays (Hospital Storage)

### Algorithms Used

* Dijkstra Shortest Path Algorithm
* Priority Queue Sorting
* Load Balancing Strategy
* Resource Allocation Logic

### Multithreading

* Background simulation thread
* Automatic patient deterioration
* Resource replenishment
* Periodic load balancing

### Performance Metrics

* Average waiting time
* Total patients served
* Emergency bypass count
* Patient transfer count
* Fairness index
* Hospital utilization statistics

## Technologies Used

* C Programming Language
* POSIX Threads (Pthreads)
* Data Structures & Algorithms
* Graph Theory
* System Simulation

## Learning Outcomes

This project demonstrates practical implementation of:

* Data Structures
* Algorithm Design
* Graph Algorithms
* Multithreading
* Resource Scheduling
* System Simulation
* Healthcare Optimization

## Author
Mahnoor Sohail

Developed as a Data Structures and Algorithms project to demonstrate real-world applications of DSA concepts in healthcare resource management.
