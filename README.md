# Alice, Bob & Eve: How TUF Actually Works
This illustration walks through how TUF's four metadata roles (Root, Timestamp, Snapshot, and Targets) work together to defend Bob from software update attacks, told through the same small story of   
-Alice (a developer),   
-Bob (a user), and   
-Eve (an attacker)  

🔗 [Canva view Link](https://canva.link/zzwzlojzlzhhft8)  
📄 [Read the PDF](./Understanding%20TUF.pdf)


📖 **Part 1:** [TUF ELI5: Software Update Attacks, Illustrated](https://github.com/haaasini01/tuf-eli5-illustrated)  
*(Start here if you haven't seen the attacks Eve tries, this piece picks up right after.)*

## What's inside

Picking up where the attacks explainer left off, this walks through what actually happens *after* Eve tries something, using the same "Alice sends Bob an update" story, now showing the checks TUF runs before Bob ever installs anything:

1. Alice Makes a New Update
2. Alice Writes Down Everything About the Update
3. Alice Puts the Information Somewhere Bob Can Find It
4. Bob Wants an Update
5. TUF Adds a Few More Documents to the Store
6. Bob Starts With the Most Trusted Information (Root)
7. Bob Checks: "Is This Really Signed by Someone I Trust?" (Signatures)
8. Bob Checks If He's Being Shown Something Old (Timestamp)
9. Bob Checks That All the Pieces Belong Together (Snapshot)
10. Bob Finds the Information About His Actual Software (Targets)
11. Bob Finally Gets the Software
12. Eve Tries One Last Time
13. Bob Gets His Update
14. So What Did TUF Actually Do?

Each act builds on the last, so a plain-language check ("does the seal match?", "has this expired?", "do the fingerprints line up?") is introduced right where Bob actually needs it, rather than front-loading TUF's four roles all at once. No prior security background needed.

## Why this exists

TUF's own documentation notes that potential adopters often find the framework hard to understand. Where the *Software Update Attacks* piece makes the **problem** TUF solves intuitive, this piece walks through the **solution**; Root, Timestamp, Snapshot, and Targets the same way: through Bob's eyes, one small decision at a time, instead of starting with role definitions and file formats.

Built as part of exploring the CNCF/LFX mentorship project ["The Update Framework (TUF): Add ELI5 documentation / video to TUF"](https://mentorship.lfx.linuxfoundation.org/project/514edf13-be1b-4b3c-a71c-2cacd81c9c8e) for potential contribution to [theupdateframework.io/docs/](https://theupdateframework.io/docs/).

## Credits

Illustrated & created by [Hasini Reddy](https://github.com/haaasini01)
