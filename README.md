# AptosLiquidity

## Contents
- `pool.move`: Core liquidity pool implementation.
- `pool_test.move`: Test cases and back-testing for the pool.
- `utils.move`: Utility functions and helpers.

## Getting Started

Clone the repository:
```bash
git clone git@github.com:xerion0712/aptosliquidity.git
```

Update submodules:
```bash
git submodule update --init --recursive
```

Run test suite:
```bash
aptos move test
```

Compile the module:
```bash
aptos init
aptos move compile --named-addresses AptosLiquidity=default --save-metadata
```

## Requirements
- Ensure your Aptos CLI is compatible with the submodule's aptos-core version
- Rust and Move programming language environment setup
