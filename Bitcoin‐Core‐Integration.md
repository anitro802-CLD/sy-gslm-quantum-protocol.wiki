# Bitcoin Core Integration (Regtest & Custom Signet)

## 1. Apply the Consensus Patch to Bitcoin Core
```bash
git clone https://github.com
cd bitcoin
git apply /path/to/sy-gslm-quantum-protocol/patches/bitcoin-core-sygslm.patch

cmake -B build \
  -DCMAKE_CXX_FLAGS="-I/path/to/sy-gslm-quantum-protocol/include" \
  -DCMAKE_EXE_LINKER_FLAGS="/path/to/sy-gslm-quantum-protocol/build/libsy_gslm_core.a"
cmake --build build -j\$(nproc)
```

## 2. Run Automated Regtest Demo & Wallet Helper
```bash
cd /path/to/sy-gslm-quantum-protocol
./scripts/run_regtest_demo.sh
python3 scripts/regtest_wallet.py --cli /path/to/bitcoin/build/bin/bitcoin-cli
```

## 3. Host a Public Custom Signet (BIP-325)
See [`docs/SIGNET_GUIDE.md`](https://github.com) for generating a `signetchallenge`, running `contrib/signet/miner`, and sharing `addnode` peering details for public testing.
