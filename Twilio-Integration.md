
### Configuring

Requires the `TWILIO_DSN` environment variable to be set. 

```
TWILIO_DSN=twilio://SID:TOKEN@default?from=FROM
```

### Incoming SMS Webhook

After ensuring that outbound texts are ready, you will want to register an incoming Message handler. You can get the authenticated URL via the `app:sms:webhook` console command.

```
$ bin/console app:sms:webhook

                                                                                                                        
 [INFO] Your SMS webhook token is:                                                                                      
                                                                                                                        
            123abcdeadbeef                                                                            
                                                                                                                        
        Your webhook URL is:                                                                                            
                                                                                                                        
            https://member-directory.wip/webhook/sms-service?token=123abcdeadbeef               

```

**Note:** If you update your `TWILIO_DSN`, you must also update the webhook token.