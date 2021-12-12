EDPs are the core engine of Email.Net, they are actually what is used to send the emails under the hood, they contain the actual logic of sending the email messages. you can use pre-defined EDPs or just provide your custom implementation.

when you install Email.NET you get an EDP by default which is `SmtpEmailDeliveryProvider` that you can use to send emails using SMTP.  
we have also other EDPs that you can use, but they exist in separate packages:

- **[Email.Net.Socketlabs](https://www.nuget.org/packages/Email.Net.Socketlabs/):** to send emails using Socketlabs.
- **[Email.Net.SendGrid](https://www.nuget.org/packages/Email.Net.SendGrid/):** to send emails using SendGrid.
- **[Email.Net.MailKit](https://www.nuget.org/packages/Email.Net.MailKit/):** to send emails using MailKit.
- **[Email.Net.Mailgun](https://www.nuget.org/packages/Email.Net.Mailgun/):** to send emails using Mailgun.
- **[Email.Net.AmazonSES](https://www.nuget.org/packages/Email.Net.AmazonSES/):** to send emails using AmazonSES.

#### SmtpEmailDeliveryProvider
SMTP EDP is the default one that you will get when installing Email.Net, you can use it to send email through SMTP you simply need to provide the server info and the credentials, and you are ready to go.

```csharp
var emailService = EmailServiceFactory.Instance
    .UseOptions(options => options.DefaultEmailDeliveryProvider = SmtpEmailDeliveryProvider.Name)
    .UseSmtp(options => {
       option.SmtpOptions = new SmtpOptions
       {
            Port = 587,
            EnableSsl = true,
            Host = "smtp.gmail.com",
            UseDefaultCredentials = false,
            Credentials = new NetworkCredential("your@gmail.com", "password"),
       }
    })
    .Create();
```

#### Creating Custom EDP
all EDPs must implement IEmailDeliveryProvider, this interface requires you to implement the following:

- `Name`: a unique name for the EDP, for example, SmtpEmailDeliveryProvider has the name "smtp_edp", Socketlabs has "socketlabs_edp" etc.
- `Send(Message message)` & `SendSync(Message message)`: the logic for sending the email message.




