# DIZYa-80 Stream Cipher
### RTL Design and Functional Verification

## Project Overview

This repository contains the RTL implementation and functional simulation of a DIZYa-80 stream cipher keystream generator.

The design uses an 80-bit secret key and an 80-bit Initialization Vector (IV) to initialize a 120-bit internal state. The initialized state is processed through multiple transformation stages to generate an 80-bit keystream.

The project focuses on understanding the hardware architecture and implementing the cryptographic transformation stages using RTL.

## Design Architecture

The implementation is organized into the following functional blocks:

**1. State Initialization**

- Accepts the 80-bit key and 80-bit IV.
- Initializes the 120-bit internal state.
- Uses an FSM-based controller to manage initialization.

**2. Round Transformation**

The round function consists of:

- XOR-based preprocessing.
- Parallel 5-bit S-box substitution.
- Linear transformation over GF(2).
- Bit permutation.

**3. Keystream Generation**

- Processes the initialized internal state.
- Extracts selected state bits.
- Combines the extracted bits to generate an 80-bit keystream.

**4. Top-Level Controller**

- Coordinates the state initialization and keystream generation modules.
- Uses control signals such as `done` and `busy`.

## Hardware Specifications

| Parameter | Description |
|---|---|
| Key size | 80 bits |
| IV size | 80 bits |
| Internal state | 120 bits |
| Keystream output | 80 bits |
| S-box | 5-bit input/output |
| Simulation tool | Xilinx Vivado XSim |

## Tools and Technologies

- Verilog HDL
- SystemVerilog
- Xilinx Vivado
- XSim
- RTL Design
- Finite State Machines
- Functional Simulation

## Verification and Results

The design was simulated using Xilinx Vivado XSim.

The verification process included:

- Testing different key and IV combinations.
- Observing internal state transitions.
- Checking keystream generation.
- Comparing outputs for repeated key-IV inputs.

The tested repeated-input cases produced matching keystream sequences. Independent reference test vectors are still needed to establish full specification correctness.

## Project Scope

The current implementation focuses on RTL-based keystream generation and its functional simulation.

The complete plaintext encryption and decryption process is not included in the current project scope.

## Contributors

This is a collaborative academic project developed by:

- Shambhavi Bansode
- Nikhil Kumar

Department of Electronics and Communication Engineering  
National Institute of Technology, Kurukshetra

## Future Scope

- Verification against independent reference test vectors.
- Further optimization of RTL architecture.
- Synthesis and timing analysis.
- Integration with a complete encryption and decryption datapath.
