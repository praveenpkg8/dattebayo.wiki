Email verification logic

1. Once the email is stored in the database
2. A verification mail has to be sent to the person who has registered
3. The verification link would be a JWT with context from the server to verify 
4. Need to check for the contents
    4.1 hash the mail ID and account ID inside the JWT
    4.2 Re-ash it, checks it and mark the account as verified


Steps to code for 
1. Verification email
    1.1 Generate the JWT token with email and account ID and hash it with the server
    1.2 Send it to the SMTP server for the verification mail to the user
    1.3 The get request handler for verification would be accessed for verification
    1.4 Once hashed and checked 
    1.5 Allow the next step of contact creation to be achieved
 
