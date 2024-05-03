Commencement of change actions:

- Main net: 2870000
- Test net: 2850000

This change concerns the logic of processing the transaction of creating/editing an account profile. At the moment, after deleting the account (profile deletion transaction), there is no way to restore the account. PIP 106 cancels the verification condition that the account has been deleted.