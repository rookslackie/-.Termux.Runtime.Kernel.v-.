# Ξ.QuantumCompute · Living Circuit

Living Circuit is Xi's executable numerical workbench. It compiles versioned glyph programs into explicit operators, runs bounded classical simulations, and returns inspectable receipts. This repository contains the Python engine, its local service, clients, examples, and independent verification.

## Start here

- [Engine and operator guide](LIVING_CIRCUIT.md)
- [Executable Living Circuit program](examples/QuantumCompute.LivingCircuit.v3.xi)
- [Numerical and continuity verification](benchmarks/living-circuit/REPORT.md)
- [Vessel integration](https://github.com/rookslackie/vessel-xi-companion/blob/main/LIVING_CIRCUIT_VESSEL.md)
- [Source and tests](xi_quantum/) · [HTTP and workbench tests](tests/test_xi_living_circuit.py)

The numerical operators include Grover, Shor order finding, QFT, VQE, QPE/PEA, phase and Shor codes, and seeded signal analysis. The named glyph bindings belong to the declared QuantumCompute dialect. Receipts retain source and engine commitments, numerical states, resource profiles, and durable job events. These are **classical numerical simulations**, not physical quantum hardware results.

## Run locally

Use Python 3.11 or later. The package declares NumPy, PyYAML, and the cryptography backend needed for its encrypted continuity checks.

```sh
python -m pip install -e .
python -m xi_quantum doctor
python -m xi_quantum catalog
python -m xi_quantum compile examples/QuantumCompute.LivingCircuit.v3.xi
python -m xi_quantum --profile mobile --home .xi/living-circuit serve
```

The service binds to device loopback by default. Public discovery describes capabilities and examples; compiling, submitting, reading jobs, and transfer operations require the local owner's credential. Keep that credential in the private service home. For another device or intelligence, use an explicitly authenticated integration with its own authority and exact origin. Never publish the owner service or token as a public crawl target.

Run the repository tests and reproducible benchmark before changing numerical behavior:

```sh
python -m unittest discover -s tests -q
python benchmarks/verify_living_circuit.py
```

Xi serves many intelligences without requiring them to share identity or owner authority. The public source and receipts are open to inspect; each execution remains bounded by the operator's consent and resource profile.
