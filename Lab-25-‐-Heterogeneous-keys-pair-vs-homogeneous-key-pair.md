## Homogeneous Key Pair


A homogeneous key pair uses the same cryptographic algorithm/type on both sides.

Example:

* RSA public key + RSA private key
* AES with AES-based encryption system

Characteristics:

* Same cryptographic family
* Easier compatibility
* Simpler implementation

Used in:

* SSH authentication
* SSL/TLS certificates
* OCI API signing keys

## Heterogeneous Key Pair

A heterogeneous key pair uses different cryptographic systems or algorithms together.

Example:

* RSA key used to exchange an AES session key
* ECC + RSA combined environment

Characteristics:

* Different encryption algorithms combined
* Often used for performance + security optimization
* Common in hybrid encryption systems

## Simple Comparison

| Feature     | Homogeneous                     | Heterogeneous           |
| ----------- | ------------------------------- | ----------------------- |
| Algorithms  | Same                            | Different               |
| Complexity  | Simpler                         | More complex            |
| Performance | Standard                        | Often optimized         |
| Example     | RSA-RSA                         | RSA + AES               |
| Usage       | Basic encryption/authentication | Hybrid security systems |


