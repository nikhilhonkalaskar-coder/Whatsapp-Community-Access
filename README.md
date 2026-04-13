 *Secure Payment-to-Community Access System*

This project demonstrates a secure and automated way to grant users access to a private community after successful payment.

*How it works*:

User completes payment
Payment gateway triggers a verified webhook
Server validates payment & generates a one-time secure token
Frontend polls the server for the token
Token is verified → private community link unlocked

*Key features*:

 Webhook signature verification for authenticity
 One-time secure token generation
 Auto-expiry for security
 Polling-based confirmation flow
 Prevents duplicate or unauthorized access

*Tech Stack*:

Node.js & Express
Webhook verification with HMAC
Token-based access control
Secure payment flow integration
