When configured, Member Directory will sync your Member Record updates with Campaign Monitor. Without any additional set up, it will keep up with adding, updating and removing email addresses. To have it leverage your record data, you will need to add several custom fields.

## Custom Fields

Add these fields to your configured mailing list. You can omit any that you do not intend to use for personalization or segmentation. They will be submitted through the API, but ignored if not present.

| Field Name | Data Type | Personalization Tag |
| ---------- | --------- | ------------------- |
| Class Year | number | `[ClassYear,fallback=]` |
| Employer | text | `[Employer,fallback=]` |
| External Identifier | text | `[ExternalIdentifier,fallback=]` |
| First Name | text | `[FirstName1,fallback=]` |
| Job Title | text | `[JobTitle,fallback=]` |
| Last Name | text | `[LastName1,fallback=]` |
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

