# Avoiding Hash Loops when making policies for a TPM 2.0 (update)

# Abstract
Some TPM2_Policy functions require knowing the NAME of an object, as calculated by the TPM. For most objects, the NAME of an object is the hash of the public area of the object.  The public area of the object includes the Policy of the object. Therefor a policy cannot typically use the NAME of the object for which the policy is to be used.  This is because it forms a “hash loop”. Calculating the NAME requires the hash of (among other things) the policy. The policy itself is a hash of (among other things) the NAME.  The paper describes how one can none-the-less create an object which behaves exactly the same as an object with such a policy.
# Background
###  PolicyAuthorize
There are two ways of effectively changing a policy after an object is created.  They are to use TPM2_PolicyAuthorize or TPM2_PolicyAUthroizeNV in the policy of the object at the time of creation. Our solution will use the TPM2_PolicyAuthorize command, which allows satisfying the policy of the object with any policy signed by the private key that corresponds to the public key using the TPM2_PolicyAuthorize command.   All by itself, this cannot be used to satisfy the requirements, because the private key referenced in the TPM2_PolicyAuthorize command might be used (or have been used) to authorize many policies other than the one we wish to be the (only) policy of the object created.
In order to use the TPM2_PolicyAuthorize command to lock an object to only one policy (call it PolicyFinal), we need to make sure that the key in the TPM2_PolicyAUthorize command can only be used once, and that it was used to sign PolicyFinal.
## NVPin Pass
The TPM has a type of NV index called a NVPIN PASS index, which can be created with a password. This index can be referred to using TPM2_PolicySecret when creating another object. When this is done, the values written to it can be set so that its password can only be used n times, until it gets reset. This index is going to be used, with n set to 1, and we are going to create a signing key that is pointing to this index for authorization.   This will limit the number of times it can be used to sign a policy to once – unless after it is used to sign something, the index is reset.  Next the NVPIN PASS resetability needs to be limited.
## Ephemeral Keys
An ephemeral key can be created in a TPM which cannot be recreated after a boot cycle.  We are going to use this key to control the resetting of the NVPIN PASS, knowing that once the key is created, and a reboot takes place, it cannot be recreated.
Boot Counter
The TPM has a boot counter that can be used to show when a key is created, by doing the creation inside an audit session and signing the audit session.
Putting it all together
* *      First we create an ephemeral key inside an audit session, and sign the audit session, so that we know what boot cycle it was created in. (Use an AIK to sign this.)
* *      Next we create an NVPIN PASS which can only be written using the ephemeral key that we just created. (The Policy will used TPM2_PolicySigned). It can be read using the policy: PolicyCommandCode(NV_Read).  We Certify the name of this NVPin, so it is obvious that this is true. 
*      We use the ephemeral key to write the NVPIN PASS so its authorization can only be used once
*      We reboot the TPM.
* Inside an audit session we:
*         ? Read the NVIndex in an audit session and note that its value is a 1 in a different boot session than the ephemeral key was created in.  .
*          ? Create a signing key (SK) with a policy that only allows it to sign using the NVPIN PASS password (using TPM2_PolicySecret(NV_PIN PASS name)
*      • Sign the audit session with the same AIK we used in the first step. This guarantees the NVindex is in the same TPM as the ephemeral key and hence cannot be incremented
*      • We create our final object, with a policy of TPM2_PolicyAuthorize(SK_Pub)
*      • We sign PolicyFinal using SK_Private, by satisfying PolicySecret(NVPIN PASS) . We can destroy SK and NVPIN PASS if we want at this time – they can no longer be used.  
*           NVPIN Pass can’t be reset, because the ephemeral key is long gone. 
*          The SK can’t sign anything because NVPIN is exhausted.
*      Our object now *provably* can ONLY be satisfied with the ONE and ONLY thing that was signed by SK.
*           This is done by satisfying PolicyFinal, and then executing PolicyAuthorize
*           (Proof is by showing the policy for the object is PolicyAuthorize, and the signed audit sessions)



