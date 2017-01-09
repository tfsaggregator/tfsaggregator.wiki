# This Wiki is being retired in favor of the new site at <https://tfsaggregator.github.io/>
> **Do not update**, it is left here to avoid breaking links


Library of utility functions. (**v2.2**)
It exposes two static methods `SendMail` and `GetEmailAddress`.

## GetEmailAddress
Retrieve the email address for a user.

You can use the DOMAIN\user form,
```
string email = Library.GetEmailAddress("WIN-3H7CMUV7KDM\\User1", "does-not-exists@example.com");
```

or the User Display name.
```
string email = Library.GetEmailAddress("User One", "does-not-exists@example.com");
```

## SendMail
Send an email using TFS current configuration.

```
string to = "test@example.com";
string subject = "Sent from a Rule";
string body = "It worked!";
Library.SendMail(to, subject, body);
```

The `From` address is configured in TFS and cannot be changed.


______

Previous topic: [logger](logger-Object)
Up: [Objects Reference](Object-Model)