When configured, Member Directory will sync your Member Record updates with Campaign Monitor. Without any additional set up, it will keep up with adding, updating and removing email addresses. To have it leverage your record data, you will need to add several custom fields.

## Custom Fields

Add these fields to your configured mailing list. You can omit any that you do not intend to use for personalization or segmentation. They will be submitted through the API, but ignored if not present.

| Field Name | Data Type | Personalization Tag |
| ---------- | --------- | ------------------- |
| Class Year | number | `[ClassYear,fallback=]` |
| Employer | text | `[Employer,fallback=]` |
| External Identifier | text | `[ExternalIdentifier,fallback=]` |
| Prefix | text | `[Prefix,fallback=]` |
| First Name | text | `[FirstName1,fallback=]` |
| Job Title | text | `[JobTitle,fallback=]` |
| Last Name | text | `[LastName1,fallback=]` |
| Suffix | text | `[Suffix,fallback=]` |
| Join Date | date | `[JoinDate,fallback=]` |
| Birth Date | date | `[BirthDate,fallback=]` |
| Local Identifier | text | `[LocalIdentifier,fallback=]` |
| Mailing Address Line 1 | text | `[MailingAddressLine1,fallback=]` |
| Mailing Address Line 2 | text | `[MailingAddressLine2,fallback=]` |
| Mailing City | text | `[MailingCity,fallback=]` |
| Mailing Country | text | `[MailingCountry,fallback=]` |
| Mailing Postal Code | text | `[MailingPostalCode,fallback=]` |
| Mailing State | text | `[MailingState,fallback=]` |
| Member Status | text | `[MemberStatus,fallback=]` |
| Middle Name | text | `[MiddleName,fallback=]` |
| Occupation | text | `[Occupation,fallback=]` |
| Preferred Name | text | `[PreferredName,fallback=]` |
| Primary Telephone Number | text | `[PrimaryTelephoneNumber,fallback=]` |
| Tags | text | `[Tags,fallback=]` |
| Update Token | text | `[UpdateToken,fallback=]` |
| LinkedIn Profile | text | `[LinkedInProfile,fallback=]` |
| Facebook Profile | text | `[FacebookProfile,fallback=]` |

## Webhooks

When a recipient uses the "Manage My Preferences" link in an email, they can update their email address. Setting up a Webhook allows Member Directory to capture that update.

To create a Webhook, use:

```
bin/console app:esp:webhook create
```

To see registered webhooks, use:

```
bin/console app:esp:webhook list
```

To delete a webhook (e.g. you created more than one), use:

```
bin/console app:esp:webhook delete --webhook-id=<the ID from list>
```

## Push Updates to Service

You can perform a mass sync of active Member information in the Email Service Provider either manually by running:

```
$ bin/console app:esp:sync
```

Or on a regular interval with a cron task (recommended)

```
0 6 * * * /usr/bin/php /path/to/member-directory/bin/console app:esp:sync >/dev/null 2>&1
```