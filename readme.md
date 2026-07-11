# Alek of Clubs

CLI tool to encode a mnemonic seed phrase **(electrum, bip39)** into a permutation of  a deck of cards, you can build yourself.

## Beta

For now, this CLI works with mnemonic seed phrases of 12 words, and a set of 35 cards since $$
\log_2(35!) \approx 132 \text{ bits}
$$
(128 bits of entropy + 4 of checksum).


## Getting Started
```
make
```
```
make install
```
### Encoding (mnemonic -> permutation)
```
alekofclubs --encode
```
### Decoding (permutation -> mnemonic)
```
alekofclubs --decode
```
*note:* you can just type strings like `a of s` and it will autocorrect to **Ace of spades**, or `1 of c` to **10 of clubs**.


## Fun fact
Inside the source code, there's a bigint implementation using 11 bit arrays. In case anyone finds it interesting.

## Authors

[Alek](https://aleklab.cloud)

## License

This project is licensed under The GNU General Public License v3.0 - see the LICENSE.md file for details
