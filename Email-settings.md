# SMTP Settings
The `web.config` file in the root of the application directory controls the mail server settings

The following example sends email from `laps@lithnet.io` using the server smtp.lithnet.io with STARTTLS enabled.
```xml
<system.net>
  <mailSettings>
    <smtp deliveryMethod="Network" from="laps@lithnet.io">
      <network host="smtp.lithnet.io" port="25" defaultCredentials="false" enableSsl="true" />
    </smtp>
  </mailSettings>
</system.net>
```

If authentication is required, you can provide credentials explicitly
```xml
<system.net>
  <mailSettings>
    <smtp deliveryMethod="Network" from="laps@lithnet.io">
      <network host="smtp.lithnet.io" port="25" userName="user" password="password" enableSsl="true" />
    </smtp>
  </mailSettings>
</system.net>
```

# Email templates
See the topic on [[Customizing log and email messages]] for information on how to change the content of the email messages sent by the application