1. Generate a random private key.

`# hexdump -n 32 -e '8/4 "%08X" 1 "\n"' /dev/random`

2. Make a public key corresponding to private key from Step 1.

3. Pass public key from Step 2 to SHA256, and then to RIPEMD160.

4. Add 00 (that is Bitcoin mainnet prefix) at the beginning of hash from Step 3.

5. Pass result of Step 4 to SHA256, and then to SHA256 again.

6. Take first 4 bytes from Step 5 and add them to the end of Step 4 result.

7. Encode result of Step 6 with Base58

**Result of Step 7 is your Bitcoin address.**







`# openssl ecparam -genkey -name secp256k1 -text -noout -outform DER | xxd -p -c 1000 | sed 's/41534e31204f49443a20736563703235366b310a30740201010420/PrivKey: /' | sed 's/a00706052b8104000aa144034200/\'$'\nPubKey: /'`
`3A7EC01B009151317EA1F0CF8581B69F895E11AB18779F1115F17990EDE91ACA`

Example:
PrivKey: 0bf9c5e148c26202aab9aa1570f255e02494be44790facad8999e9ea62ad7f3a
PubKey: 04749995a3c43c71ea312cffadeea4ef99739c072cbd38912e7b1d894d6cf62485436cd0c19b3a36704e983f791918b0ea070a843350931cddaccde60c4f110d3e

Pass it through the sha256 function, then the ripemd160 function :
C0CBEC6E4B3F537A68F64F65B68998158E211B92
Add 00 to the begining.

It is called “network byte” and means we are on Bitcoin main network.
00C0CBEC6E4B3F537A68F64F65B68998158E211B92

Then take the four first bytes of the sha256 hash of the sha256 hash of this word and append it to the end.
# The hash from which you take the first four bytes
B4AE3A0DCF1AAD584327FDB0974BBCBE3E19C2A6A2F9A29D7303C3A0D526910F
# The result
00C0CBEC6E4B3F537A68F64F65B68998158E211B92B4AE3A0D
Then base58check encode it :
1JaR2gwbg2vFvgHvshaL61HmCitaCGaBgQ


Note:
Simple bash script to make Bitcoin private key:
# hexdump -n 32 -e '8/4 "%08X" 1 "\n"' /dev/random
