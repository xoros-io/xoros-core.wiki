1. Generate a random private key.

`# hexdump -n 32 -e '8/4 "%08X" 1 "\n"' /dev/random`

2. Make a public key corresponding to private key from Step 1.

3. Pass public key from Step 2 to SHA256, and then to RIPEMD160.

`# echo -n "41b5112670e848a16a2188674211fd1f24db145db7d867b32ebb5ba46a6d11c3" | xxd -r -p - | openssl dgst -sha256 | openssl dgst -ripemd160`

4. Add 00 (that is Bitcoin mainnet prefix) at the beginning of hash from Step 3.

5. Pass result of Step 4 to SHA256, and then to SHA256 again.

6. Take first 4 bytes from Step 5 and add them to the end of Step 4 result.

7. Encode result of Step 6 with Base58

**Result of Step 7 is your Bitcoin address.**

