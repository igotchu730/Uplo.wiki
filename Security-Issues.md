## Security Issues
* **Identify any security concerns related to your software.**
Potential of illegal and harmful files by users.
Having no login system will mean lack of user authentication.
Data breaches, sensitive data about users or files they uploaded can be exposed.
* **Identify sensitive information stored by your software and explain how you plan to protect it.**
Private user credentials
IP addresses, upload timestamps and file access logs
Protection Plan
All sensitive data will be hash and salted using BCrypt.
Apply restricted policies to IAM Users on AWS.
AWS Access keys will be roasted every 90 days per CIS AWS Benchmark.
* **Identify possible attack vectors—ways malicious users could try to exploit your software to gain unauthorized access. This includes root access to your server, access to other users' sensitive information (e.g., via XSS attacks), root access to your database, etc. Explain your protection plan.**
Uploading of malicious files. 
Solution: Strict file type validation and sanitation.
SQL Injections.
Solution: Use parameterized queries.
Server-side request forgery.
Solution: Use presigned URLs.
***

