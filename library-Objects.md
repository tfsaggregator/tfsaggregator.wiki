
Library of utility functions.
It exposes only one static method `SendMail`.

## SendMail
Send an email using TFS current configuration.

```
string to = "test@example.com";
string subject = "Sent from a Rule";
string body = "It worked!";
Library.SendMail(to, subject, body);
```

The `From` address is configured in TFS.


______

Previous topic: [logger](logger-Object)
Up: [Objects Reference](Object-Model)