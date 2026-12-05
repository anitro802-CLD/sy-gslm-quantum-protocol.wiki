# Consensus Specification (`OP_2` / SegWit v2)

## 1. Output Script (`scriptPubKey`)
A SY-GSLM output locks funds to a 32-byte commitment under Witness Version 2 (`OP_2`):
* **Byte 0:** `0x52` (`OP_2`)
* **Byte 1:** `0x20` (`OP_PUSHBYTES_32`)
* **Bytes 2–33:** $\text{SHA256}(\text{"SY-GSLM/program/v1"} \parallel pk_{\text{classical}} \parallel pk_{\text{pq}})$

## 2. Address Encoding (BIP-350 Bech32m)
Addresses use Bech32m checksums (`0x2bc830a3`) with witness version `2` (`z`):
* **Mainnet:** `bc1z...`
* **Testnet / Signet:** `tb1z...`
* **Regtest:** `bcrt1z...`

## 3. Witness Validation Rules
1. **Stack Count:** `witness.stack.size()` MUST equal `1`.
2. **Payload Size:** `witness.stack[0].size()` MUST equal `2,480` bytes (`~620 vBytes` under BIP-141 witness discounting).
3. **Program Binding:** Recomputing $\text{SHA256}(\text{"SY-GSLM/program/v1"} \parallel pk_{\text{classical}} \parallel pk_{\text{pq}})$ MUST match the 32-byte witness program.
4. **Sighash Digest:** Transaction digest commits to all prevouts, input amounts, input `scriptPubKeys`, sequences, and outputs via domain-separated `TaggedHash("SY-GSLM/sighash/v1", msg)`.
5. **Hybrid Spend Authorization:** Both classical and post-quantum signatures MUST verify against the sighash digest; failure of either returns `SCRIPT_ERR_QUANTUM_SYGSLM_FAILED`.
