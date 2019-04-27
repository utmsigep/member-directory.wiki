### Member

| Property | Type |
| -------- | ---- |
| localIdentifier | `string`, unique |
| externalIdentifier | `string`, unique |
| status | `Status` |
| firstName | `string` |
| preferredName | `string` |
| middleName | `string` |
| lastName | `string` |
| joinDate | `date` |
| classYear | `int` |
| isDeceased | `boolean` |
| employer | `string` |
| title | `string` |
| occupation | `string` |
| notes | `text` |

### MemberStatus

| Property | Type |
| -------- | ---- |
| code | `string` |
| label | `string` |

### MemberAddress

* label string
* address string
* city string
* state string
* postalCode string
* country string
* sort int

### MemberEmail

* label string
* email string
* sort int

### MemberLink

* label string
* url string
* sort int

### MemberPhoneNumber

* label string
* phoneNumber string
* isSMS bool
* sort int
