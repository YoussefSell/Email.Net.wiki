Channels are the core engine of Email.Net, they are actually what is used to send the emails under the hood, and they contain the actual logic of sending the email messages. you can use pre-defined channels or just provide your custom implementation.

when you install Email.NET you get a channel by default which is `SmtpEmailDeliveryProvider` that you can use to send emails using SMTP, we have also other channels that you can use, but they exist in separate packages:

- **[Email.Net.Socketlabs](https://github.com/YoussefSell/Email.Net/tree/master/src/EmailDeliveryChannels/Email.NET.Socketlabs):** to send emails using Socketlabs.
- **[Email.Net.SendGrid](https://github.com/YoussefSell/Email.Net/tree/master/src/EmailDeliveryChannels/Email.NET.SendGrid):** to send emails using SendGrid.
- **[Email.Net.MailKit](https://github.com/YoussefSell/Email.Net/tree/master/src/EmailDeliveryChannels/Email.NET.MailKit):** to send emails using MailKit.
- **[Email.Net.Mailgun](https://github.com/YoussefSell/Email.Net/tree/master/src/EmailDeliveryChannels/Email.NET.Mailgun):** to send emails using Mailgun.
- **[Email.Net.AmazonSES](https://github.com/YoussefSell/Email.Net/tree/master/src/EmailDeliveryChannels/Email.NET.AmazonSES):** to send emails using AmazonSES.

#### SmtpEmailDeliveryProvider
SMTP channel is the default one that you will get when installing Email.Net, you can use it to send email through SMTP you simply need to provide the server info and the credentials, and you are ready to go.

##### Setup
in order to use the SMTP channel, you call the `UseSmtp()` method and pass the required options.

```csharp
// register SMTP channel with EmailServiceFactory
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

// register SMTP channel with Dependency Injection (you must install Email.NET.DependencyInjection package)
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

- `UseGmailSmtp()`: set the SMTP options to use the Gmail SMTP server for sending the emails.
- `UseOutlookSmtp()`: set the SMTP options to use the Outlook SMTP server for sending the emails.

```csharp
// get the email service
EmailServiceFactory.Instance
    // use Gmail SMTP
    .UseSmtp(options => options.UseGmailSmtp("your-email@gmail.com", "password"))
    // or to use Outlook SMTP
    .UseSmtp(options => options.UseOutlookSmtp("your-email@outlook.com", "password"))
    .Create();
```

##### Custom channel data
what if you want to send the emails using different SMTP options without changing the default configuration, for example using your customer SMTP configuration, you can achieve that using channel data in the `Message` object, by using the [PassChannelData](https://github.com/YoussefSell/Email.Net/wiki/Message#passchanneldata) method.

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

#### Creating a Custom channel
creating your own channel is pretty simple and straightforward, it is just a matter of creating a class that implements the `IEmailDeliveryProvider` interface, which requires you to implement the following:

- `Name`: a unique name for the channel, for example, SmtpEmailDeliveryProvider has the name "smtp_channel", Socketlabs has "socketlabs_channel" etc, with a naming convention of "{channel_name}_channel"
- `Send(Message message)` & `SendSync(Message message)`: the logic for sending the email message.

we have put together a template that you can use to create a channel, all you have to do is add the logic and name of your channel, you can also check existing channel codes for reference.



