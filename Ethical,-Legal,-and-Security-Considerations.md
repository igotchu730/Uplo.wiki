Topics to Address:
# Ethical Issues
* **Identify any ethical concerns related to your software.**
<br/>We will have access on the Amazon S3 console during development. This means that we will have access to user files unless we restrict our console access, which we plan to do with IAM policies. We will also restrict access to the S3 bucket to only presigned URLs.
* **Does your software meet users' privacy expectations?**
<br/>Yes, we plan to have a privacy section on the web app to explain what users can expect.
* **Could your software result in discrimination based on race, gender, religion, or other factors? How does your software address these concerns?**
No, because the software does not let users add any specific information in regards to race, gender, religion, etc.
* **Can your software be misused by some users to harm others or the public? How do you prevent this?**
<br/>Yes. As our app is a user upload based app, users may upload illegal or malicious content. To prevent this, we will need access to users files and at some point implement content moderation through Amazon Rekognition.


# Legal Issues
* **Identify any legal concerns related to your software.**
<br/>Users could potentially upload/share copyrighted material and/or illegal and harmful files via our software. 
* **Is your software complying with all licensing agreements? List all third-party software you plan to use and ensure you have the right to use them as intended.**
<br/>N/A
* **Are there any intellectual property constraints from your client or the owner of some dataset you need to use? List them.**
<br/>Yes, the only dataset we will utilize or obtain from the client are files, files metadata, and the ip address of the uploader/client.
* **Can your users use your app to break the law, post copyrighted works on your web app, steal information, etc.?**
<br/>Yes and No. No user information can be stolen because we are not going to implement a system that has users give any private information, such as user login/password. As for copyright, we are still figuring that out.

# Security Issues
* **Identify any security concerns related to your software.**
<br/>Potential of illegal and harmful files by users.
Having no login system will mean lack of user authentication.
Data breaches, sensitive data about users or files they uploaded can be exposed.
* **Identify sensitive information stored by your software and explain how you plan to protect it.**
<br/>Private user credentials
IP addresses, upload timestamps and file access logs
Protection Plan
All sensitive data will be hash and salted using BCrypt.
Apply restricted policies to IAM Users on AWS.
AWS Access keys will be roasted every 90 days per CIS AWS Benchmark.
* **Identify possible attack vectors—ways malicious users could try to exploit your software to gain unauthorized access. This includes root access to your server, access to other users' sensitive information (e.g., via XSS attacks), root access to your database, etc. Explain your protection plan.**
Uploading of malicious files. 
<br/>Solution: Strict file type validation and sanitation.
SQL Injections.
<br/>Solution: Use parameterized queries.
Server-side request forgery.
<br/>Solution: Use presigned URLs.

# Compliance
We will have our website comply with a variety of laws for international use; including:
* GDPR 
* CCPA
* CPRA
* COPPA 
* CalOPPA
* EU Cookie Law
* Eraser Button Law
* DMCA 
* ADA
<br/>
Users will be able to access Terms and Conditions as well as Privacy Policy pages detailing data security, user consent, and major privacy compliance.
<br/>

