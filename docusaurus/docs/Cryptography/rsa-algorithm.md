# RSA Algorithm
In RSA-based cryptography, a user's **private key** (which can be used to sign messages, or decrypt messages sent to that user) is a **pair of large prime numbers** chosen at random and kept secret.

A user's **public key** (which can be used to verify messages from the user, or encrypt messages so that only that user can decrypt them) is the **product of the prime numbers**.


## History
The initialism "RSA" comes from the surnames of Ron Rivest, Adi Shamir and Leonard Adleman, who publicly described the algorithm in 1977.

An equivalent system was developed secretly in 1973 at GCHQ, the British signals intelligence agency, by the English mathematician Clifford Cocks. That system was declassified in 1997.


## Wrapping (Maximum value)
Computers don't do well with arbitrarily large numbers. We can make sure that the numbers we are dealing with do not get too large by choosing a maximum number and only dealing with numbers less than the maximum. We can treat the numbers like the numbers on an analog clock. Any calculation that results in a number larger than the maximum gets wrapped around to a number in the valid range.

In RSA, this maximum value (call it max) is obtained by multiplying two random prime numbers.


## Public and Private Keys
To create a RSA key pair, first randomly pick the two prime numbers to obtain the maximum (`max`).

Then pick a number to be the public key `pub`. 


As long as you know the two prime numbers, you can compute a corresponding private key `priv` from this public key.

This is how factoring relates to breaking RSA - factoring the maximum number into its component primes allows you to compute someone's private key from the public key and decrypt their private messages.


## Encrypting and Decrypting
RSA uses two matching keys: a public key to encrypt a message and a private key to decrypt it.

First, it turns the message into numbers.

The public key scrambles them through repeated multiplication, keeping only the remainder after division by a fixed number.

The private key reverses the process to recover the original message.

Anyone can use your public key to send you an encrypted message, while you keep the private key secret.

Cloudflare has a great [explainer](https://blog.cloudflare.com/a-relatively-easy-to-understand-primer-on-elliptic-curve-cryptography/#a-toy-rsa-algorithm) with an example.


## References
- https://en.wikipedia.org/wiki/RSA_cryptosystem
- https://blog.cloudflare.com/a-relatively-easy-to-understand-primer-on-elliptic-curve-cryptography/