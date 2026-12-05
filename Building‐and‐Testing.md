# Building & Testing the C++20 Reference Library

## 1. Compile Library, Tests & CLI Utilities
```bash
git clone https://github.com
cd sy-gslm-quantum-protocol

cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
ctest --test-dir build --output-on-failure
```

## 2. Encode & Decode `bc1z...` Addresses
```bash
# Generate a deterministic OP_2 witness program and bc1z / tb1z / bcrt1z addresses
./build/encode_address

# Decode a Bech32m OP_2 address back into its 34-byte scriptPubKey
./build/encode_address bcrt1z...
```

## 3. Build a Raw SegWit v2 Spending Transaction
```bash
./build/build_regtest_tx <FUNDING_TXID_HEX> <VOUT> <AMOUNT_SATS> [DEST_SPK_HEX]
```

## 4. Docker One-Command Build
```bash
docker build -t sy-gslm-protocol .
docker run --rm sy-gslm-protocol
```
