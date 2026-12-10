## What is the CIA Triad?

The CIA Triad is a foundational security framework that consists of 3 primary objectives within information security:

- Confidentiality
- Integrity
- Availability

Security controls/procedures are often created around supporting one or more of these objectives.

## Examples of each objective

Confidentiality ensures that information is only accessible to authorised users and systems.
We can implement this via multi factor authentication or RBAC permissions.

Integrity ensures that data remains accurate, complete and unaltered except through authorised changes.
We can protect the integrity of our data intact by file hashing, this means that any single changes make to a file will change its hash value which we can use to compare against the original.

Availability ensures that data and systems remain accessible when they are needed by authorised users.
This means that if whatever reason a file is corrupted, we should have a backup of this, ready to restore so the data can be accessed.

## Real World Examples within Microsoft 365 environments

- Confidentiality = MFA and Conditional Access
- Integrity = Audit logs and file versioning
- Availability = Exchange Online mailbox recovery and Deleted Items retention
