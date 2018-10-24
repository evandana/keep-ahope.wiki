# Instructions to Authorize a User

1. Login to Parse dashboard with an Admin account
1. Navigate to Browser > User and find the user's email in the `email` column.
    - Copy the `objectId` value (referenced as the `UserId`)
1. Navigate to Browser > Role
1. Click `View relation` in the `users` column
1. Click `Attach existing rows from _User`
1. Paste the `UserId` into the field in the form, then click `Attach`
1. Test that the user now has access