# Elevate-lab-Task4

# Password Security & Authentication Analysis

## Introduction
Passwords are a critical part of system security. However, weak passwords and poor storage methods are still a major cause of security breaches. This report explains how passwords are stored, how attackers crack weak passwords, and why strong authentication mechanisms like MFA are essential.

---

## How Passwords Are Stored (Hashing vs Encryption)

Passwords are **not stored in plain text** on secure systems. Instead, they are usually stored using **hashing**.

### Hashing
- Converts a password into a fixed-length string called a hash  
- One-way process, the original password cannot be recovered  
- Used specifically for password storage  

### Encryption
- Converts data into an unreadable format using a key  
- Two-way process, data can be decrypted back to original form  
- Used for protecting files, messages, or backups, not passwords  

### Conclusion
Passwords should always be hashed, not encrypted. If encrypted passwords are exposed along with the key, all passwords become readable.

---

## Identifying Different Hash Types

Different systems use different hashing algorithms. The most common ones are:

### MD5
- Produces a 32-character hash  
- Very fast and insecure  
- Easily cracked using modern tools  

### SHA-1
- Produces a 40-character hash  
- More secure than MD5 but now considered broken  
- Vulnerable to collision and fast cracking  

### bcrypt
- Uses salting and multiple hashing rounds  
- Much slower by design  
- Strong against brute-force and dictionary attacks  

### Observation
MD5 and SHA-1 are weak for password storage. bcrypt is much safer.

---

## Generating Password Hashes (Real Example)

**Plain Password:**
`password123`


### Hashed Values
- **MD5:**  
  `482c811da5d5b4bc6d497ffa98491e38`

- **SHA-1:**  
  `cbfdac6008f9cab4083784cbd1874f76618d2a97`

Each algorithm generates a different output even for the same password.

**Key Point:**  
The system never stores `password123`. It only stores the hash.

---

## Cracking Weak Hashes Using Wordlists

If a password is weak, attackers can crack it using **wordlists**.

### Common Wordlist Passwords
- 123456  
- password  
- admin  
- welcome  

Tools like Hashcat compare hashes generated from wordlists with stored hashes.

### Result
- MD5 and SHA-1 hashes of weak passwords are cracked within seconds  
- bcrypt hashes take much longer due to built-in delays  

---

## Brute Force vs Dictionary Attacks

### Dictionary Attack
- Uses predefined wordlists  
- Fast and effective against common passwords  
- Fails if the password is unique or complex  

### Brute Force Attack
- Tries every possible character combination  
- Guaranteed to work eventually  
- Very time-consuming for long passwords  

### Example
- `admin123` fails quickly in dictionary attacks  
- `G7@kP!9xQ` resists both attacks for a long time  

---

## Why Weak Passwords Fail

Weak passwords fail because:
- They are short  
- They use common words or patterns  
- They appear in leaked databases  
- They lack complexity  

### Examples of Weak Passwords
- password  
- 123456  
- qwerty  
- admin@123  

Attackers rely on automation, leaked data, and logic rather than random guessing.

---

## Multi-Factor Authentication (MFA) and Its Importance

MFA adds an extra layer of security beyond passwords.

### Common MFA Factors
- Something you know: password  
- Something you have: OTP, mobile app  
- Something you are: fingerprint, face ID  

### Why MFA Matters
- Prevents login even if the password is cracked  
- Stops most real-world account takeover attacks  
- Essential for email, banking, cloud, and admin accounts  

---

## Recommendations for Strong Authentication

- Use bcrypt or Argon2 for password hashing  
- Enforce a minimum password length of 12 characters  
- Avoid common and reused passwords  
- Enable Multi-Factor Authentication by default  
- Lock accounts after multiple failed login attempts  
- Educate users about password hygiene  
- Regularly audit and update authentication systems  

---

## Final Outcome

This task demonstrates how password attacks work and why weak authentication fails. It clearly shows that:
- Hashing is essential for password security  
- Weak hash algorithms are dangerous  
- Weak passwords are easy to crack  
- MFA significantly reduces risk  

Understanding these concepts is critical for defending real-world systems against password-based attacks.


