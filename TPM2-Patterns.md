This paper talks about TPM programming patterns and then gives some examples of how they can be used.
Table of Contents

# Pattern 1: Create a signing key that can only be used once

1. *      Create an ephemeral key. 
These keys only last during the power cycle during which they were created. An audit session with a GetAuditDigest command can be used to establish which power cycle they exist during, as the signature includes the power cycle number.
1. Create an NVPinPass that can only be written with the ephemeral key
1. Use the ephemeral key to write the number 1 in NVPinPass
1. Reboot the system. This eliminates the ephemeral key from the system.
1. Start an audit session during which you:
1. read the value of the NVPinPass as verifiy its value is 1
1. create a key that is locked to the NVPinPass

At this point the key can only be used once, because when the password is used, the NVPinPass will decrement to a zero, preventing it from being used again.
Note: After you use this key, you can delete both the NVPinPass and the signing key. They can never be used again, so they are just taking up space.


# Use cases for signing keys that can only be used once

## Solving Hash Loops 
Hash loops occur usually when you are trying to create a policy for an object, and the policy itself refers to the object’s name. Since the name of an object is formed by hashing in part the policy itself, you wind up with a hash loop.
Hash loops can be avoided by using a PolicyAuthorize. However in order to prove that the policy of an object is unchangeable, you use a one use only fixedTPM key. Such a key is used to approve a PolicyAuthorize, and since it can only  be used once, it can only approve one policy. 
## Creating an NV index whose name is unique to a particular TPM
If an NV index is created that only allows writing with a policy, and that policy requires a PolicySigned, AND the signature must come from a key that can only be used once, then only one NV index can have the Name the index has once it is signed. This is because writing the index causes the name to change, and the policy contains the public key of the key, making it unique.
While multiple NV indexes can be made with the same policy and index number (on different TPMs), only one such index can be written.
## Making a symmetric key which can be duplicated to a fixed number of TPMs, but which can only be used to sign on the original TPM. (It can verify signature with all duplicated copies.)

We will create a key that has an OR for its policy. There will be three legs to the OR, one used for signing, one used for signature verification and one used for duplication.  The basic idea is to make the leg used for signing only satisfiable on one TPM. The other two legs can use PolicyCommandCode for signature verification and duplication.
So the question devolves to: How can a policy be written than can only be satisfied (provably) on a single TPM.
#### First solution
If a unique NV index is created on a TPM, and a policy written into that index (once) as in the last example, then a symmetric key can be created which requires satisfying the policy in the index when signing with the key.  
Note that restricting symmetric keys to only be able to sign on one TPM and verify signatures on other TPMs is not something that is generally possible with arbitary security components, which is why symmetric key are often not considered as a solution for quantum mechanical resistant signatures. 
#### Second solution
Note that if the original TPM has a fixedTPM key which has a NULL password (such as an SRK), then PolicySecret can be used, pointing to that object as a requirement for signing with the symmetric key as well, since the key is fixedTPM, it can only reside on one TPM. This solution is better than the NV index solution usually because it does not burn an NV index. 


# Turning a symmetric signature into an asymmetric signature
Suppose a local symmetric signature is used to verify the firmware of a small component (SC) in a larger product that has a TPM. The symmetric key is generally not known to a remote verifier, as exchanging symmetric keys is not easy to do securely, and having a verifier with a large number of symmetric keys for verification purposes is a high value target. If instead the local TPM on the product is set to know the key (for verification purposes only), then the SC can 
1. Sign a nonced hash of its firmware)
1. Send the signature to the TPM
The user then:
1. Has the tpm start an audit session
1. Has the TPM verify the signatures
1. Uses TPM2_GetAuditDigest to produce an asymmetric signature over the audited session using an AIK.
At this point, a remote verifier can, using the asymmetric AIK public key, verifiy that the TPM has verfied the symmetric signature. 

# Using audited signature to “quote” TPM actions (including GetCapability)
Generally speaking the “Quote” command can only be used to determine the state of the hash of all the PCR values. It was present in the TPM 1.2, and continues to be used in software originally designed for that platform. However TPM 2.0 allows a ‘quote’ of any action of the TPM through the use of the GetAuditDigest command.
A session is started as an audit session, and then when the TPM command or commands are finished, a quote over the hash of all those commands and responds can be obtained by using a TPM2_GetAuditDigest command. If the set of commands is preceded by a GetTime command the result of that command can be compared to the time that is part and parcel to any signature to see if the commands run during the audit session are recent compared to the quote.
In particular, one can open an audit session, do a GetTime, then a ReadPCRs, then GetSessionAuditDigest. At this point, you have a signature over the individual PCRs, and also the PCR_Counter. By comparing the time in the GetTime to the time in the signature over the digest, one can see than not much time has elapsed since the challenge (included in the latter) was sent. 
The one problem with this, is that it requires the Endorsement Hierarchy approval to do the TPM2_GetAuditDigest command.  This was supposedly for privacy reasons. (This makes no sense, as it requires the attacker to be able to run arbitrary commands on the machine, and any such attacker has many much worse things it can do than use the TPM2_GetAuditDigest command.) In any event, the solution is to put into the policy of the endorsement hierarchy: PolicyCommandCode(GetAuditDigest). This then allows anyone who has the rights to use an AIK and is resident on the machine to use the GetAuditDigest command.



