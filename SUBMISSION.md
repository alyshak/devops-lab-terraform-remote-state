# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `terraform/` with your `.tf` files (no state, no `.terraform/`)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste the error of the second `terraform apply` while the first held the lock. What was written in S3 to cause it (`.tflock`), and what do you do if the process holding the lock crashed (`terraform force-unlock`) and what could go wrong?

**Your answer:**

Error message: operation error S3: PutObject, https response error
│ StatusCode: 412, RequestID: R9TT1GVF517N2BHX, HostID:
│ Sv/e+OzS5WJKm4iO6/fFCh/frG/ZkvDEDtdi/LHeHosLawNIygrBhVhijXRljn/BtaFEg0/Y4BtQBkuvUVkEkOvBVZWKksm3,
│ api error PreconditionFailed: At least one of the pre-conditions
│ you specified did not hold
│ Lock Info:
│   ID:        d206ed39-6ead-6ace-9aac-4fc84b0eac0d
│   Path:      clippy-tfstate-alisha-686699774218/clippy/staging/terraform.tfstate
│   Operation: OperationTypeApply
│   Who:       anupshakya@alyshak
│   Version:   1.17.3
│   Created:   2026-12-11 14:22:55.766337659 +0000 UTC
│   Info:      
│ 
│ 
│ Terraform acquires a state lock to protect the state from being
│ written
│ by multiple users at the same time. Please resolve the issue above
│ and try
│ again. For most commands, you can disable locking with the
│ "-lock=false"
│ flag, but this is not recommended.

Terraform put a .tflock file in S3. It works like a “busy” sign,

I make sure Terraform has stopped. Then I use terraform force-unlock with the lock ID to clear the stuck lock.

Terraform commands could change the same state file and overwrite each other’s work.

### Q2. Paste `aws s3api list-object-versions` for your state key. Which version would you restore after a bad apply and how did you do it? What did `terraform plan` say afterwards?

**Your answer:**

i will pick the version before the bad change
I used get-object to download the old state as old.tfstate. Then I used put-object to upload it to the same S3 key, making it the current version.
terraform plan said 0 to add, 1 to change, 0 to destroy

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

== Your code ==
PASS  terraform fmt -check is clean
PASS  a backend "s3" block exists
PASS  the backend uses the bucket clippy-tfstate-alisha-686699774218
PASS  the backend uses native locking (use_lockfile = true), not DynamoDB
PASS  the backend has encrypt = true and a key
PASS  no state file, .terraform/ or tfvars committed
PASS  no AWS keys in the repository
== The state bucket ==
PASS  the bucket clippy-tfstate-alisha-686699774218 exists
PASS  versioning is Enabled
PASS  default encryption is on
PASS  all four public access block options are on
PASS  the state object clippy/staging/terraform.tfstate exists in the bucket
PASS  the state has at least 3 versions (initial migration, the bad apply, your rollback)
PASS  no stale lock is left (clippy/staging/terraform.tfstate.tflock)
== Terraform and the real world ==
PASS  no local state file: terraform/terraform.tfstate is absent or empty
PASS  the remote state tracks the three parameters
PASS  the three real parameters hold the values in the code (the bad apply is undone)
PASS  terraform plan finds nothing to change

ALL CHECKS PASSED (18/18)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**
Checking account 686699774218
Your handle: alisha
PASS  no parameters under /clippy/alisha/staging
PASS  the state bucket clippy-tfstate-alisha-686699774218 is gone
PASS  no .terraform/ directory or state file left in terraform/

TEARDOWN VERIFIED (3/3) in account 686699774218
