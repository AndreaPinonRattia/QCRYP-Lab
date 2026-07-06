# QCRYP-Lab

Laboratory reports for the **Quantum Cryptography (QCRYP)** course of the Master in Cybersecurity (UPC). This repository details the practical implementation, mathematical derivation, and simulation of quantum algorithms, error correction codes, and key distribution protocols using the IBM Qiskit framework.

---

## Module 1: Introduction to Qiskit, State Estimation, and Communication Protocols
*This module explores the fundamental operations of quantum information, state tomography, and secure transmission via entanglement*.

### Introduction to the Qiskit Environment
Exploration of single and multiple qubit systems using the IBM Quantum Composer. The work covers state manipulation using quantum gates (X, Y, Z, H), entanglement demonstrations (generation of Bell states), and the visualization of measurements, relative phases, and wave function collapse on the Q-sphere.

### Quantum State Estimation
Application of quantum tomography techniques to estimate pure and mixed states. It involves the analytical calculation of density matrix coordinates (evaluating Pauli observables) and their empirical validation on physical IBM quantum hardware, analyzing deviations introduced by SPAM errors and device decoherence.

### Quantum Communication Protocols
Implementation of the Super-dense Coding protocol to transmit two classical bits using a single entangled qubit. The security of the channel against eavesdropping is mathematically analyzed and simulated, demonstrating how external observation destroys coherence and alerts of an attacker's presence with a 50% error rate.

---

## Module 2: Quantum Error Correction and Key Exchange
*This module focuses on mitigating noise in quantum channels and securely establishing cryptographic keys*.

### Quantum Error Correction
Implementation and analysis of a Quantum Repetition Code. The laboratory covers the design of encoders and decoders to correct bit-flip errors and mitigate vulnerabilities against phase-flip errors. Furthermore, the circuit is deployed on a physical Quantum Processing Unit (QPU) to demonstrate how the extreme depth required by Toffoli gates degrades fidelity in NISQ devices.

### Quantum Key Exchange
Analytical and practical implementation of the BB84 quantum key distribution protocol over an intercepted channel. The activities detail the transmission of 15 qubits, basis reconciliation over a public channel, discarding mismatched bits, and using check qubits to reveal alterations. Finally, the information reconciliation phase is probabilistically evaluated using binomial distributions.

---

## Module 3: Quantum Fourier Transform and Phase Estimation
*This module addresses the fundamental subroutines for advanced quantum algorithms*.

### Quantum Fourier Transform (QFT)
Detailed study of the Quantum Fourier Transform (QFT) and its inverse (IQFT). The practice documents the step-by-step mathematical derivation of state transformations in a 3-qubit computational basis and the implementation of the circuits in Qiskit. The perfect reversibility of the transformation is empirically demonstrated, successfully retrieving the original classical state from its fractional superposition.

### Quantum Phase Estimation (QPE)
Design of the Quantum Phase Estimation algorithm to extract the eigenvalues of unitary operators. The laboratory evaluates the direct relationship between phase resolution and the number of counting bits used in the register, comparing the mathematical precision between a 3-qubit system (which captures the value 100% deterministically) versus the residual probability distribution that occurs when using an insufficient number of qubits.

---

## Author
Andrea Piñón Rattia