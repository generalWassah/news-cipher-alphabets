# 🔐 NEWS Cipher Alphabets

NEWS Cipher Alphabets is a symmetric encryption implementation that extends the classical Vigenère cipher through reversible diffusion and non-repeating key expansion.

It introduces four directional NEWS functions: **North, East, West, and South**, derived from Homogeneous Linear Diophantine Equations (HLDEs).

## ✨ Enhancements

### Alpha — Key Expansion
- Expands a conventional Vigenère key into a non-repeating key sequence.
- Applies Vigenère-style encryption using the expanded key.

### Beta — NEWS Diffusion
- Applies reversible NEWS diffusion directly to the plaintext without block division.
- Uses a conventional repeating Vigenère key for encryption.
- Uses recurrence-based computation to avoid explicit large matrix operations.

### Gamma — Combined Implementation
- Combines Alpha and Beta.
- Applies NEWS diffusion to plaintext and non-repeating key expansion.
- Uses recurrence-based computation to avoid explicit large matrix operations.

## 📖 Encryption and Decryption

1. **Diffusion:** Transforms plaintext using a selected NEWS function.
2. **Diffusion Mode:** Transforms plaintext using a selected diffusion mode function together with a selected NEWS function.
3. **Key Expansion:** Expands the original key into a non-repeating sequence.
4. **Encryption:** Combines the plaintext or transformed plaintext and expanded key through Vigenère-style modular arithmetic.
5. **Decryption:** Reverses the operations to recover the original plaintext.

## 🔬 Mathematical Foundation

The NEWS functions are derived from HLDEs and provide structured reversible transformations. Their compact recurrence-based implementation offers a computational alternative to explicit matrix multiplication and supports different alphabet sizes.

## ⚠️ Security Note

The design explores improved ciphertext distribution and reversible diffusion. Statistical properties, including an index of coincidence approaching \(1/26\) for a 26-character alphabet, do not independently establish cryptographic security. Independent cryptanalysis is necessary before deployment in security-critical applications.