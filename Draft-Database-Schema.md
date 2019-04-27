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

### Status

* code string
* label string

### Address

* label string
* address string
* city string
* state string
* postalCode string
* country string
* sort int

### Email

* label string
* email string
* sort int

### Link

* label string
* url string
* sort int

### PhoneNumber

* label string
* phoneNumber string
* isSMS bool
* sort int
