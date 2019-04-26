### Person

* memberId (unique)
* externalId (unique)
* status (`ALUMNUS`, `BROTHER`, `HONORARY`, `CONSTITUENT`, `RESIGNED`, `RESIGNED_PENDING`, `RESIGNED_LIFE_MEMBER`, `EXPELLED`, `EXPELLED_PENDING`, `QUIT_LM_REFUND`, `REMOVE_CANDIDATE`, `REMOVE_ACCEPTED`)
* firstName
* preferredName
* middleName
* lastName
* joinDate
* classYear int
* affiliation
* isDeceased boolean
* employer
* title
* occupation

### Address

* type (`HOME`, `WORK`, `OTHER`)
* address
* city
* state
* postalCode
* country
* sort int

### Email

* type (`HOME`, `WORK`, `OTHER`)
* email
* sort int

### Link

* label
* url
* sort int

### PhoneNumber

* type (`MOBILE`,`HOME`,`WORK`, `OTHER`)
* phoneNumber
* sort
