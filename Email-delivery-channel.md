EDPs are the core engine of Email.Net, they are actually what is used to send the emails under the hood, and they contain the actual logic of sending the email messages. you can use pre-defined EDPs or just provide your custom implementation.

when you install Email.NET you get a channel by default which is `SmtpEmailDeliveryProvider` that you can use to send emails using SMTP, we have also other channels that you can use, but they exist in separate packages:

- **[Email.Net.Socketlabs](https://github.com/YoussefSell/Email.Net/tree/master/src/EmailDeliveryChannels/Email.NET.Socketlabs):** to send emails using Socketlabs.
- **[Email.Net.SendGrid](https://github.com/YoussefSell/Email.Net/tree/master/src/EmailDeliveryChannels/Email.NET.SendGrid):** to send emails using SendGrid.
- **[Email.Net.MailKit](https://github.com/YoussefSell/Email.Net/tree/master/src/EmailDeliveryChannels/Email.NET.MailKit):** to send emails using MailKit.
- **[Email.Net.Mailgun](https://github.com/YoussefSell/Email.Net/tree/master/src/EmailDeliveryChannels/Email.NET.Mailgun):** to send emails using Mailgun.
- **[Email.Net.AmazonSES](https://github.com/YoussefSell/Email.Net/tree/master/src/EmailDeliveryChannels/Email.NET.AmazonSES):** to send emails using AmazonSES.

#### SmtpEmailDeliveryProvider
SMTP EDP is the default one that you will get when installing Email.Net, you can use it to send email through SMTP you simply need to provide the server info and the credentials, and you are ready to go.

##### Setup
in order to use the SMTP EDP, you call the `UseSmtp()` method and pass the required options.

```csharp
// register SMTP EDP with EmailServiceFactory
EmailServiceFactory.Instance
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

// register SMTP EDP with Dependency Injection (you must install Email.NET.DependencyInjection package)
services.AddEmailNet(options => options.DefaultEmailDeliveryProvider = SmtpEmailDeliveryProvider.Name)
    .UseSmtp(options => {
       option.SmtpOptions = new SmtpOptions
       {
            Port = 587,
            EnableSsl = true,
            Host = "smtp.gmail.com",
            UseDefaultCredentials = false,
            Credentials = new NetworkCredential("your@gmail.com", "password"),
       }
    });
```
Note: there are pre-defined SMTP configurations that you can use for a quick setup

- `UseGmailSmtp()`: set the SMTP options to use Gmail SMTP server for sending the emails.
- `UseOutlookSmtp()`: set the SMTP options to use Outlook SMTP server for sending the emails.

```csharp
// get the email service
EmailServiceFactory.Instance
    // use Gmail SMTP
    .UseSmtp(options => options.UseGmailSmtp("your-email@gmail.com", "password"))
    // or to use Outlook SMTP
    .UseSmtp(options => options.UseOutlookSmtp("your-email@outlook.com", "password"))
    .Create();
```

##### Custom EDP data
what if you want to send the emails using different SMTP options without changing the default configuration, for example using your customer SMTP configuration, you can achieve that using EDP data in the `Message` object, by using the [PassEdpData](https://github.com/YoussefSell/Email.Net/wiki/Message#passedpdata) method.

```csharp
// get the email service
var emailService = EmailServiceFactory.Instance
    .UseOptions(options => options.DefaultEmailDeliveryProvider = SmtpEmailDeliveryProvider.Name)
    .UseSmtp(options => options.UseGmailSmtp("your-email@gmail.com", "password"))
    .Create();

// create the message
var message = EmailMessage.Compose()
    .To("to@email.net")
    .WithSubject("test email")
    .WithHtmlContent("<p>this is a test email</p>")
    .UseCustomSmtpOptions(new SmtpOptions
    {
        Port = 25,
        EnableSsl = true,
        Host = "client.smtp.server.com",
        UseDefaultCredentials = false,
        Credentials = new NetworkCredential("username", "password"),
     })
    .Build();

// send the message
var result = emailService.Send(message);
```

#### Creating Custom EDP
creating your own EDP is pretty simple and straightforward, it is just a matter of creating a class that implements the `IEmailDeliveryProvider` interface, which requires you to implement the following:

- `Name`: a unique name for the EDP, for example, SmtpEmailDeliveryProvider has the name "smtp_edp", Socketlabs has "socketlabs_edp" etc, with a naming convention of "{edp_name}_edp"
- `Send(Message message)` & `SendSync(Message message)`: the logic for sending the email message.

we have put together a template that you can use to create an EDP, all you have to do is to add the logic and name of your edp, you can also check existing EDPs code for reference.



