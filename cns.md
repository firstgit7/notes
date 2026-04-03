Here is a comprehensive set of study notes based on your syllabus, structured unit-wise and topic-wise, complete with definitions, formulas, examples, and summaries.

---

# Unit 3: Symmetric and Asymmetric Key Ciphers

## Topic 3.1: Symmetric Key Ciphers (Block & Stream Ciphers)

### Clear Definitions
*   **Symmetric Key Cipher**: A type of encryption where the same secret key is used for both encryption and decryption.
*   **Block Cipher**: A cipher that processes data in fixed-size blocks (e.g., 64-bit or 128-bit) at a time.
*   **Stream Cipher**: A cipher that encrypts data one bit or byte at a time, continuously.
*   **Feistel Cipher**: A symmetric structure used in block ciphers where the data is split into two halves, and multiple rounds of processing are applied.

### Detailed Explanations
**Block Cipher Principles & Algorithms**
Block ciphers rely on *Confusion* (making the relationship between the key and ciphertext complex) and *Diffusion* (spreading the plaintext statistics across the ciphertext).
*   **DES (Data Encryption Standard)**: Uses a 64-bit block and a 56-bit key. It is a 16-round Feistel network. Considered insecure now due to short key length.
*   **AES (Advanced Encryption Standard)**: Replaced DES. Processes 128-bit blocks using keys of 128, 192, or 256 bits. Uses Substitution-Permutation Network (SPN) rather than Feistel.
*   **Blowfish**: A 64-bit block cipher with variable key lengths (32 to 448 bits). Uses a 16-round Feistel network and key-dependent S-boxes.
*   **IDEA (International Data Encryption Algorithm)**: Operates on 64-bit blocks with a 128-bit key. Uses a mix of operations from different algebraic groups (XOR, addition mod $2^{16}$, multiplication mod $2^{16}+1$).
*   **Block Cipher Operations (Modes)**:
    *   *ECB (Electronic Codebook)*: Each block encrypted independently.
    *   *CBC (Cipher Block Chaining)*: Previous ciphertext XORed with current plaintext.
    *   *CFB/OFB/CTR*: Turn block ciphers into stream ciphers.

**Stream Ciphers**
*   **RC4**: A widely used stream cipher based on a variable-size key generating a pseudo-random keystream, which is XORed with the plaintext.
*   **RC5**: *Note: RC5 is technically a fast block cipher* designed by Ron Rivest, featuring variable block size, key size, and number of rounds. It heavily relies on data-dependent rotations.

### Diagrams & Visuals
*   **Visual 1: DES Feistel Structure Flowchart**
    *   *Description*: A block split into Left ($L_0$) and Right ($R_0$). $R_0$ goes into a function $f$ with Subkey $K_1$. Output is XORed with $L_0$ to become $R_1$. $R_0$ becomes $L_1$.
    *   *Recommendation*: `[Embed image of DES Feistel Network]` *(Caption: Standard 16-round Feistel structure used in DES)*
*   **Visual 2: Cipher Block Chaining (CBC) Mode**
    *   *Description*: Plaintext block 1 is XORed with Initialization Vector (IV), then encrypted. The output ciphertext block 1 is XORed with Plaintext block 2 before encryption.
    *   *Recommendation*: `[Embed image of CBC Mode Encryption]` *(Caption: CBC Mode showing error propagation and IV usage)*

### Procedures/Steps: AES Encryption Round
1.  **SubBytes**: Non-linear byte substitution using a lookup table (S-box).
2.  **ShiftRows**: Cyclically shifting the last three rows of the state matrix.
3.  **MixColumns**: Mathematical mixing of each column to provide diffusion.
4.  **AddRoundKey**: XORing the state matrix with the round's subkey.

### Applications
*   **AES**: Disk encryption (BitLocker), Wi-Fi security (WPA2), VPNs.
*   **RC4**: Legacy web encryption (WEP, early SSL/TLS - now deprecated).
*   **Blowfish**: Password hashing (bcrypt).

### Examples
*   **Example 1: Stream Cipher XOR Logic**
    If Plaintext = `1010` and Keystream = `1100`.
    Ciphertext = Plaintext $\oplus$ Keystream = `1010` $\oplus$ `1100` = `0110`.
*   **Example 2: CBC Mode Calculation**
    Let $P_1 = 5, P_2 = 7$, IV = 2, Key $K=3$. Simple encryption $E_K(x) = x + K$.
    $C_1 = E_K(P_1 \oplus IV) = E_3(5 \oplus 2) = E_3(7) = 10$.
    $C_2 = E_K(P_2 \oplus C_1) = E_3(7 \oplus 10) = E_3(13) = 16$.

### Tables: Block Cipher Comparison
| Feature | DES | AES | Blowfish | IDEA |
| :--- | :--- | :--- | :--- | :--- |
| **Block Size** | 64 bits | 128 bits | 64 bits | 64 bits |
| **Key Size** | 56 bits | 128/192/256 bits | 32-448 bits | 128 bits |
| **Structure** | Feistel | SPN | Feistel | Algebraic Mix |
| **Rounds** | 16 | 10/12/14 | 16 | 8.5 |

### Key Formulas/Equations
*   **Stream Cipher Encryption/Decryption**:
    $$C_i = P_i \oplus K_i$$
    $$P_i = C_i \oplus K_i$$
*   **CBC Mode Encryption**:
    $$C_i = E_K(P_i \oplus C_{i-1})$$ where $C_0 = IV$.

### Summary
*   Symmetric ciphers use one key for both encryption and decryption.
*   Block ciphers (AES, DES) process fixed blocks; Stream ciphers (RC4) process bit-by-bit.
*   AES is the current global standard, replacing the outdated DES.
*   Modes of operation (like CBC and CTR) allow block ciphers to securely encrypt large data.

---

## Topic 3.2: Asymmetric Key Ciphers

### Clear Definitions
*   **Asymmetric Key Cryptography**: Also known as Public Key Cryptography; uses a mathematically linked key pair: a Public Key (to encrypt) and a Private Key (to decrypt).
*   **Primitive Roots**: A number $g$ is a primitive root modulo $p$ if every number coprime to $p$ can be expressed as a power of $g \pmod p$.
*   **Elliptic Curve Cryptography (ECC)**: An approach to public-key cryptography based on the algebraic structure of elliptic curves over finite fields.

### Detailed Explanations
*   **Principles of Public Key Cryptosystems**: Solves the "key distribution problem" of symmetric ciphers. Anyone can send an encrypted message using the receiver's public key, but only the receiver's private key can decrypt it.
*   **RSA Algorithm**: Based on the mathematical difficulty of factoring large prime numbers.
*   **Diffie-Hellman Key Exchange**: Allows two parties to jointly establish a shared secret key over an insecure channel. It is *not* used for encryption, only key exchange.
*   **Elgamal Cryptographic System**: Based on the Diffie-Hellman key exchange; its security relies on the difficulty of computing discrete logarithms.
*   **Elliptic Curve Arithmetic & ECC**: Uses the equation $y^2 = x^3 + ax + b$. It provides the same level of security as RSA but with vastly smaller key sizes (e.g., 256-bit ECC equals 3072-bit RSA).

### Diagrams & Visuals
*   **Visual 1: Asymmetric Encryption Process**
    *   *Description*: Sender uses Receiver's Public Key to lock the plaintext. Receiver uses their Private Key to unlock the ciphertext.
    *   *Recommendation*: `[Embed image of Public Key Encryption Flow]` *(Caption: The public/private key pairing mechanism)*
*   **Visual 2: Elliptic Curve**
    *   *Description*: A graph showing a symmetric curve plotted on X and Y axes, demonstrating point addition (drawing a line through $P$ and $Q$ to find $-R$, then reflecting to $R$).
    *   *Recommendation*: `[Embed image of Point Addition on Elliptic Curve]` *(Caption: Elliptic Curve Arithmetic: $P + Q = R$)*

### Procedures/Steps: RSA Algorithm
1.  **Key Generation**:
    *   Select two large primes, $p$ and $q$.
    *   Calculate modulus $n = p \times q$.
    *   Calculate Euler's totient $\phi(n) = (p-1) \times (q-1)$.
    *   Choose public exponent $e$ such that $1 < e < \phi(n)$ and $gcd(e, \phi(n)) = 1$.
    *   Calculate private key $d$ such that $d \equiv e^{-1} \pmod{\phi(n)}$.
2.  **Encryption**: $C = M^e \pmod{n}$
3.  **Decryption**: $M = C^d \pmod{n}$

### Applications
*   **RSA**: Secure web browsing (SSL/TLS certificates), secure key exchange.
*   **Diffie-Hellman**: Ephemeral key establishment in TLS and IPSec.
*   **ECC**: Cryptocurrencies (Bitcoin uses secp256k1), mobile device security (due to low power/memory requirements).

### Examples
*   **Example 1: RSA Calculation**
    *   $p = 3, q = 11 \Rightarrow n = 33$.
    *   $\phi(n) = (3-1)(11-1) = 20$.
    *   Choose $e = 3$ (since $gcd(3, 20) = 1$).
    *   Find $d$: $3 \times d \equiv 1 \pmod{20} \Rightarrow d = 7$ (since $21 \pmod{20} = 1$).
    *   *Encrypt* $M = 2$: $C = 2^3 \pmod{33} = 8$.
    *   *Decrypt* $C = 8$: $M = 8^7 \pmod{33} = 2097152 \pmod{33} = 2$.
*   **Example 2: Diffie-Hellman Exchange**
    *   Public parameters: Prime $q = 23$, Primitive root $\alpha = 5$.
    *   Alice chooses private $X_A = 4$. Computes public $Y_A = 5^4 \pmod{23} = 4$.
    *   Bob chooses private $X_B = 3$. Computes public $Y_B = 5^3 \pmod{23} = 10$.
    *   Alice computes shared key $K = (Y_B)^{X_A} \pmod{23} = 10^4 \pmod{23} = 18$.
    *   Bob computes shared key $K = (Y_A)^{X_B} \pmod{23} = 4^3 \pmod{23} = 64 \pmod{23} = 18$. Shared secret is 18.

### Tables: Symmetric vs. Asymmetric
| Feature | Symmetric Ciphers | Asymmetric Ciphers |
| :--- | :--- | :--- |
| **Keys** | 1 Shared Key | 2 Keys (Public & Private) |
| **Speed** | Very Fast | Slow (computationally heavy) |
| **Primary Use** | Bulk data encryption | Key exchange, Digital Signatures |
| **Examples** | AES, DES, Blowfish | RSA, ECC, Diffie-Hellman |

### Key Formulas/Equations
*   **RSA Encryption**:
    $$C \equiv M^e \pmod{n}$$
*   **Diffie-Hellman Shared Secret**:
    $$K = (Y_B)^{X_A} \pmod{q} = (Y_A)^{X_B} \pmod{q}$$
*   **Elliptic Curve Equation (Weierstrass form)**:
    $$y^2 = x^3 + ax + b$$

### Summary
*   Asymmetric cryptography utilizes public-private key pairs to solve key distribution issues.
*   RSA security relies on factoring large primes; Elgamal and DH rely on discrete logarithms.
*   Diffie-Hellman enables secure key exchange over public channels.
*   ECC provides strong security with significantly shorter keys, optimizing speed and bandwidth.

---

# Unit 4: Cryptographic Hash Functions, MACs, and Digital Signatures

## Topic 4.1: Cryptographic Hash Functions

### Clear Definitions
*   **Hash Function**: A mathematical algorithm that maps data of arbitrary size to a fixed-size bit string (hash value/digest).
*   **Collision Resistance**: It is computationally infeasible to find two different inputs that hash to the same output.
*   **Avalanche Effect**: A small change in the input (even one bit) results in a drastically different hash output.

### Detailed Explanations
*   **Requirements and Security**: A secure hash must be One-Way (pre-image resistant), Weak Collision Resistant (second pre-image resistant), and Strong Collision Resistant.
*   **Two Simple Hash Functions**:
    1.  *Bitwise XOR*: XORing all blocks of the message. Highly insecure (easy to forge).
    2.  *One-bit circular shift XOR*: Shifts the hash value by one bit before XORing the next block, providing slight randomization.
*   **Hash Functions Based on CBC**: Using a block cipher in CBC mode, where the final ciphertext block serves as the hash digest.
*   **Secure Hash Algorithms (SHA)**: Developed by NIST. SHA-1 (160-bit, deprecated), SHA-2 (SHA-256, SHA-512), and SHA-3 (Keccak algorithm). SHA-512 processes data in 1024-bit blocks and outputs a 512-bit digest.

### Diagrams & Visuals
*   **Visual 1: Cryptographic Hash Process**
    *   *Description*: Variable-length message padded and fed into sequential compression functions along with initialization vectors, outputting a fixed-length digest.
    *   *Recommendation*: `[Embed image of SHA-512 Message Processing]` *(Caption: Merkle-Damgård construction used in SHA-2)*

### Procedures/Steps: General SHA-512 Process
1.  **Padding**: Append a '1' bit followed by '0's to the message.
2.  **Length Appending**: Append the original message length as a 128-bit block (total length is now a multiple of 1024).
3.  **Initialization**: Initialize 8 working variables (hash buffers) with constant values.
4.  **Processing**: Process each 1024-bit block through 80 rounds of logical operations and additions.
5.  **Output**: The final 8 buffers are concatenated to form the 512-bit hash.

### Applications
*   Password verification (storing hashes instead of plain text).
*   File integrity checking (checksums).
*   Blockchain and Cryptocurrency (Proof of Work).

### Examples
*   **Example 1: Simple XOR Hash**
    Message blocks: `1010`, `0111`, `1100`.
    Hash = `1010` $\oplus$ `0111` = `1101`.
    `1101` $\oplus$ `1100` = `0001`. The digest is `0001`.
*   **Example 2: Avalanche Effect**
    Input: "Hello" -> SHA256 -> `185f8db32271fe25f561a6fc938b2e264306ec304eda518007d1764826381969`
    Input: "hello" -> SHA256 -> `2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824`

### Key Formulas/Equations
*   **Pre-image Resistance (One-Wayness)**:
    Given $h$, it is hard to find $x$ such that $H(x) = h$.
*   **Collision Resistance**:
    It is hard to find $x_1 \neq x_2$ such that $H(x_1) = H(x_2)$.

### Summary
*   Hash functions map arbitrary data to fixed-size digests securely.
*   Crucial requirements include pre-image and collision resistance.
*   SHA-2 is the industry standard for ensuring data integrity.
*   Simple XOR hashes are structurally too weak for cryptographic security.

---

## Topic 4.2: Message Authentication Codes (MAC)

### Clear Definitions
*   **Message Authentication Code (MAC)**: A short piece of information used to authenticate a message, confirming it came from the stated sender and has not been changed.
*   **HMAC (Hash-based MAC)**: A specific construction for calculating a MAC involving a cryptographic hash function in combination with a secret cryptographic key.
*   **CMAC (Cipher-based MAC)**: A block cipher-based MAC algorithm that overcomes the security deficiencies of CBC-MAC (DAA).

### Detailed Explanations
*   **Requirements for MACs**: Must provide message authentication and integrity. An attacker should not be able to generate a valid MAC for a new message, even if they have seen valid MACs for other messages.
*   **Security of MACs**: Vulnerable to brute-force attacks on the key space and known-plaintext attacks. Key size must be sufficiently large.
*   **MACs Based on Hash Functions (HMAC)**: Uses a hash function (like SHA-256) and a secret key. It hashes the key and the message together twice (nested) to prevent length extension attacks.
*   **MACs Based on Block Ciphers**:
    *   *DAA (Data Authentication Algorithm)*: Based on DES in CBC mode. Obsolete due to 64-bit block size vulnerabilities.
    *   *CMAC*: Improved block-cipher MAC that uses subkeys to securely authenticate messages of any length.

### Diagrams & Visuals
*   **Visual 1: HMAC Structure**
    *   *Description*: The Key is XORed with `ipad`, concatenated with the Message, and hashed. This inner hash is then concatenated with the Key XORed with `opad`, and hashed again.
    *   *Recommendation*: `[Embed image of HMAC Construction Flowchart]` *(Caption: The nested hashing structure of HMAC)*

### Procedures/Steps: HMAC Generation
1.  Pad the key $K$ to the block size of the hash function (e.g., 512 bits) to create $K^+$.
2.  XOR $K^+$ with `ipad` (0x36 repeated) to generate the inner key.
3.  Append the message $M$ to this inner key and calculate the hash.
4.  XOR $K^+$ with `opad` (0x5C repeated) to generate the outer key.
5.  Append the hash result from step 3 to the outer key and calculate the final hash.

### Applications
*   API Authentication (e.g., AWS API requests using HMAC-SHA256).
*   IPSec (AH and ESP protocols use HMACs for integrity).
*   JSON Web Tokens (JWT) signing.

### Examples
*   **Example 1: Why simple Hash(K || M) fails**
    If an attacker sees $Hash(Key || Message)$, they can append data to the message and compute the hash for the new message without knowing the key (Length Extension Attack). HMAC prevents this by nested hashing.
*   **Example 2: DAA Vulnerability**
    If $MAC(M) = X$, an attacker could potentially manipulate block sequences in CBC-MAC if messages are of variable length, which is why CMAC is preferred.

### Tables: Hash vs. MAC
| Feature | Cryptographic Hash | MAC |
| :--- | :--- | :--- |
| **Input** | Message only | Message + Secret Key |
| **Security Goal** | Integrity | Integrity + Authentication |
| **Use Case** | File checksum, Passwords | API Security, Bank Transfers |

### Key Formulas/Equations
*   **HMAC Formula**:
    $$HMAC(K, M) = H((K^+ \oplus opad) \parallel H((K^+ \oplus ipad) \parallel M))$$
    *Where $H$ is the hash function, $K^+$ is padded key, $\parallel$ is concatenation.*

### Summary
*   MACs provide both data integrity and origin authentication using a shared secret key.
*   HMAC utilizes existing hash functions (like SHA) securely against extension attacks.
*   CMAC is the modern standard for generating MACs using block ciphers like AES.
*   Unlike digital signatures, MACs do not provide non-repudiation (since both parties share the same key).

---

## Topic 4.3: Digital Signatures

### Clear Definitions
*   **Digital Signature**: A mathematical scheme for verifying the authenticity, integrity, and non-repudiation of digital messages or documents.
*   **Non-repudiation**: The assurance that the sender of information is provided with proof of delivery and the recipient is provided with proof of the sender's identity, so neither can later deny processing the information.

### Detailed Explanations
*   **Digital Signatures Basics**: The sender hashes the message and encrypts the hash with their *Private Key*. The receiver decrypts the signature with the sender's *Public Key* and compares the hash.
*   **Elgamal Digital Signature Scheme**: A randomized signature scheme based on the discrete logarithm problem. A single message can have multiple valid signatures due to a random variable $K$ chosen per signature.
*   **Elliptic Curve Digital Signature Algorithm (ECDSA)**: The elliptic curve analogue of the Digital Signature Algorithm (DSA). Highly efficient and used widely in modern systems.
*   **RSA-PSS (Probabilistic Signature Scheme)**: An enhancement of RSA signatures. Instead of signing a simple hash, PSS adds random padding (salt) to the hash before signing, preventing certain attacks on basic RSA signatures.

### Diagrams & Visuals
*   **Visual 1: Digital Signature Process**
    *   *Description*: Sender -> Hash Function -> Digest -> Encrypt with Private Key -> Digital Signature. Sent alongside the document. Receiver decrypts signature with Public Key, hashes document, and compares the two digests.
    *   *Recommendation*: `[Embed image of Digital Signature Signing and Verification]` *(Caption: End-to-end Digital Signature Workflow)*

### Procedures/Steps: RSA Signature Generation & Verification
**Signing**:
1.  Alice computes the hash of message $M$: $h = H(M)$.
2.  Alice encrypts $h$ using her Private Key $d$: $S = h^d \pmod n$.
3.  Alice sends $(M, S)$ to Bob.

**Verifying**:
1.  Bob receives $(M, S)$.
2.  Bob decrypts $S$ using Alice's Public Key $e$: $h' = S^e \pmod n$.
3.  Bob computes the hash of the received message: $h = H(M)$.
4.  If $h == h'$, the signature is valid.

### Applications
*   Software distribution (code signing).
*   Financial transactions (cryptocurrency transfers via ECDSA).
*   E-Governance (E-Signatures on legal documents).

### Examples
*   **Example 1: Non-repudiation scenario**
    Alice signs a contract to buy a car for \$10,000 using her private key. Later, she claims she never agreed. The dealer can prove her agreement mathematically because *only* Alice's private key could have created that specific signature verifiable by her public key.
*   **Example 2: ECDSA in Bitcoin**
    Bitcoin uses the `secp256k1` curve for ECDSA. When a user sends Bitcoin, they sign the transaction with their private key. The network verifies it with their public key (which is their wallet address).

### Tables: MAC vs. Digital Signature
| Feature | MAC | Digital Signature |
| :--- | :--- | :--- |
| **Key Used** | Shared Symmetric Key | Private Key (Sign), Public Key (Verify) |
| **Authentication** | Yes | Yes |
| **Non-Repudiation**| No (Either party could make it) | Yes (Only sender has private key) |
| **Algorithms** | HMAC, CMAC | RSA-PSS, ECDSA, Elgamal |

### Key Formulas/Equations
*   **Basic RSA Signature Generation**:
    $$S \equiv (H(M))^d \pmod{n}$$
*   **Basic RSA Signature Verification**:
    $$H(M) \equiv S^e \pmod{n}$$

### Summary
*   Digital signatures offer authentication, data integrity, and non-repudiation.
*   RSA-PSS provides a mathematically secure, randomized version of RSA signing.
*   ECDSA offers high security with smaller key sizes, dominating mobile and blockchain tech.
*   Unlike MACs, digital signatures prove origin to third parties since only the sender possesses the private key.

---

# Unit 5: Network and Internet Security

## Topic 5.1: Transport-Level Security

### Clear Definitions
*   **Transport Layer Security (TLS)**: A cryptographic protocol designed to provide communications security over a computer network (successor to SSL).
*   **HTTPS (HTTP Secure)**: An extension of HTTP. It uses TLS to encrypt the data transmitted between a web browser and a website.
*   **SSH (Secure Shell)**: A cryptographic network protocol for operating network services securely over an unsecured network, primarily used for remote command-line login.

### Detailed Explanations
*   **Web Security Considerations**: Web traffic is vulnerable to eavesdropping, modification, and spoofing. Security can be implemented at the Network layer (IPSec), Transport layer (TLS), or Application layer (S/MIME).
*   **Transport Level Security (TLS)**: Consists of the *TLS Record Protocol* (provides basic security services to higher-layer protocols) and the *TLS Handshake Protocol* (allows server and client to authenticate each other and negotiate an encryption algorithm and keys).
*   **HTTPS**: By operating HTTP on top of TLS, HTTPS encrypts the URL, document contents, form data, and cookies. It operates on port 443.
*   **SSH**: Provides secure remote logon. It authenticates the server to the client, securely establishes a session key, and encrypts all subsequent traffic.

### Diagrams & Visuals
*   **Visual 1: TLS Handshake Protocol**
    *   *Description*: A sequence diagram showing ClientHello, ServerHello, Certificate Exchange, Key Exchange, and Finished messages between Client and Server.
    *   *Recommendation*: `[Embed image of TLS 1.2 / TLS 1.3 Handshake]` *(Caption: Client and Server negotiating cipher suites and exchanging keys)*

### Procedures/Steps: Simplified TLS Handshake
1.  **Client Hello**: Client sends supported cipher suites and a random number.
2.  **Server Hello**: Server chooses a cipher suite, sends its certificate (containing public key), and a random number.
3.  **Key Exchange**: Client verifies the certificate, generates a Pre-Master Secret, encrypts it with the server's public key, and sends it.
4.  **Session Keys**: Both compute a Master Secret from the random numbers and Pre-Master Secret. Session keys are generated.
5.  **Secure Communication**: All further data is encrypted using symmetric encryption (e.g., AES) with the session keys.

### Applications
*   E-commerce banking websites (HTTPS).
*   Remote server administration (SSH).
*   Securing REST APIs.

### Examples
*   **Example 1: HTTP vs HTTPS in Packet Sniffing**
    If a user logs into `http://example.com`, Wireshark shows the password in plaintext. If `https://example.com`, Wireshark only shows encrypted TLS Application Data.
*   **Example 2: SSH Port Forwarding**
    Using SSH to securely tunnel unencrypted traffic (like VNC or HTTP) through a secure encrypted channel to a remote server.

### Summary
*   TLS secures transport-layer communication, ensuring privacy and data integrity.
*   HTTPS is simply HTTP encapsulated within a TLS connection.
*   The TLS Handshake establishes shared symmetric keys using asymmetric cryptography.
*   SSH replaces insecure protocols like Telnet and FTP for remote server management.

---

## Topic 5.2: IP Security (IPSec)

### Clear Definitions
*   **IPSec**: A suite of protocols for securing network connections at the IP layer by authenticating and encrypting each IP packet.
*   **Security Association (SA)**: A one-way logical connection between a sender and a receiver that affords security services to the traffic carried on it.
*   **ESP (Encapsulating Security Payload)**: Provides confidentiality (encryption), data origin authentication, and connectionless integrity.
*   **AH (Authentication Header)**: Provides data integrity and origin authentication, but *no* encryption (confidentiality).

### Detailed Explanations
*   **IP Security Overview & Policy**: IPSec operates at the Network Layer. A Security Policy Database (SPD) determines if traffic should bypass IPSec, be discarded, or be processed by IPSec.
*   **Transport Mode vs. Tunnel Mode**:
    *   *Transport Mode*: Encrypts/authenticates only the IP payload (data). Original IP header is kept. Used for host-to-host.
    *   *Tunnel Mode*: Encrypts/authenticates the *entire* original IP packet. Adds a new IP header. Used for VPNs (Gateway-to-Gateway).
*   **Authentication Header (AH) Protocol**: Injects a header immediately following the IP header. Secures the payload and mutable fields of the IP header. (Rarely used today compared to ESP).
*   **Encapsulating Security Payload (ESP)**: Encrypts the payload and adds an ESP header, ESP trailer, and ESP Authentication Data. It is the workhorse of modern VPNs.

### Diagrams & Visuals
*   **Visual 1: IPSec Tunnel vs Transport Mode**
    *   *Description*: Diagram showing packet structure. Transport Mode: `[IP Header][IPSec Header][Payload]`. Tunnel Mode: `[New IP Header][IPSec Header][Original IP Header][Payload]`.
    *   *Recommendation*: `[Embed image of IPSec Packet Formats]` *(Caption: Comparison of Transport and Tunnel modes using ESP)*

### Procedures/Steps: IPSec Outbound Processing
1.  Packet arrives at the IP layer.
2.  System checks the Security Policy Database (SPD) based on source/dest IP and ports.
3.  If policy dictates IPSec, system looks up the Security Association Database (SAD) for keys/algorithms.
4.  IPSec headers (AH/ESP) are applied, payload is encrypted/hashed.
5.  Packet is routed to destination.

### Applications
*   Site-to-Site Virtual Private Networks (VPNs).
*   Remote Access VPNs for corporate employees.
*   Securing routing protocols (e.g., OSPFv3).

### Examples
*   **Example 1: Tunnel Mode for Branch Offices**
    Branch A (New York) connects to Branch B (London). PCs at both branches use normal private IPs. The gateways encapsulate these packets in IPSec Tunnel mode, sending them over the public internet securely using public IPs.
*   **Example 2: ESP vs AH Configuration**
    If a company only wants to ensure packets aren't tampered with (e.g., routing updates), they might use AH. If they are sending proprietary source code, they *must* use ESP for confidentiality.

### Tables: AH vs. ESP
| Protocol | Confidentiality (Encryption) | Authentication | Integrity |
| :--- | :--- | :--- | :--- |
| **AH** | No | Yes (Includes IP Header) | Yes |
| **ESP** | Yes | Yes (Payload only) | Yes |

### Summary
*   IPSec operates at the Network Layer, making it transparent to applications.
*   Tunnel Mode encapsulates the whole IP packet (used in VPNs), while Transport Mode only secures the payload.
*   ESP provides encryption and authentication; AH provides only authentication.
*   Security Policies (SPD) and Security Associations (SAD) govern how IPSec processes traffic.

---

## Topic 5.3: Electronic-Mail Security

### Clear Definitions
*   **S/MIME (Secure/Multipurpose Internet Mail Extensions)**: A standard for public key encryption and signing of MIME data in emails.
*   **PGP (Pretty Good Privacy)**: A widely used cryptographic software suite for encrypting, decrypting, and signing emails and files.
*   **Web of Trust**: A decentralized trust model used by PGP, where users sign each other's public keys to verify identities, unlike the centralized Certificate Authority (CA) model.

### Detailed Explanations
*   **Internet-mail Security & Format**: Standard email (SMTP) sends data in plaintext, vulnerable to interception. MIME allows non-text attachments.
*   **Email Threats**: Eavesdropping, message modification, spoofing (phishing), and spam.
*   **Comprehensive Email Security**: Requires Authentication (proving who sent it), Confidentiality (encryption), and Integrity.
*   **S/MIME**: Heavily relies on centralized PKI (Public Key Infrastructure) and X.509 Certificates. Integrated natively into corporate email clients like Microsoft Outlook.
*   **PGP**: Developed by Phil Zimmermann. Uses a hybrid cryptosystem: a random session key encrypts the message (symmetric, e.g., IDEA/AES), and the recipient's public key encrypts the session key (asymmetric, e.g., RSA).

### Diagrams & Visuals
*   **Visual 1: PGP Encryption and Signing Process**
    *   *Description*: A flowchart showing the message being hashed and signed with the sender's private key, then compressed, encrypted with a symmetric session key, and the session key encrypted with the receiver's public key.
    *   *Recommendation*: `[Embed image of PGP Cryptographic Operations]` *(Caption: Hybrid cryptography in PGP for confidentiality and authentication)*

### Procedures/Steps: Sending a PGP Encrypted & Signed Email
1.  **Sign**: Sender creates a hash of the message and encrypts the hash with their Private Key (Digital Signature).
2.  **Compress**: The signature and message are compressed (usually ZIP).
3.  **Encrypt Data**: Sender generates a random one-time symmetric Session Key and encrypts the compressed block.
4.  **Encrypt Key**: Sender encrypts the Session Key with the Receiver's Public Key.
5.  **Transmit**: The encrypted message and encrypted session key are sent together.

### Applications
*   Journalists protecting sources (PGP).
*   Corporate email encryption and digital signing (S/MIME).
*   Encrypted file storage.

### Examples
*   **Example 1: PGP Web of Trust**
    Alice wants Bob's public key. Alice knows Charlie, and Charlie has verified Bob's key. Because Alice trusts Charlie (and Charlie signed Bob's key), Alice's software automatically trusts Bob's key without a central authority.
*   **Example 2: S/MIME Corporate Use**
    An employee sends an HR document. The email client uses a corporate-issued X.509 certificate to encrypt the email so only the HR manager can read it.

### Tables: PGP vs. S/MIME
| Feature | PGP | S/MIME |
| :--- | :--- | :--- |
| **Trust Model** | Web of Trust (Decentralized) | PKI / Certificate Authorities (Centralized) |
| **Primary User Base** | Individuals, Privacy Advocates | Enterprises, Corporate Environments |
| **Key Format** | PGP Keys | X.509 Certificates |

### Key Formulas/Equations
*   **PGP Hybrid Encryption Concept**:
    $Ciphertext = E_{K_S}(M \parallel Signature)$
    $Encrypted\_Key = E_{PU_B}(K_S)$
    *Where $K_S$ is the symmetric session key, and $PU_B$ is Bob's public key.*

### Summary
*   Standard email is unencrypted; S/MIME and PGP provide necessary confidentiality and integrity.
*   PGP uses a decentralized "Web of Trust" and hybrid encryption for efficiency.
*   S/MIME is built into most enterprise email clients and relies on centralized Certificate Authorities.
*   Comprehensive email security mitigates threats like spoofing, eavesdropping, and tampering.
