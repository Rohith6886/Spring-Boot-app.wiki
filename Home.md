Rest API End Points

# Employee Registration 

http://localhost:8065/api/register
Action: PUT

## Request
{
"email": "@gmail.com",
"passoword": null,
"firstName": "BhaskaraRao",
"middleName": "",
"lastName":  "dantanala",
"gender": 1,
"mobile_number": 9866298417,
"currentAddress": "pedaparupudi",
"currentAddressType": 1,
"permanentAddress": "pedaparupudi",
"nationality": "indian",
"religion": "hindu",
"dob": null ,
"bloodGroup": null,
"marritalStatus": 1,
"guardianName": null
}

## Response

### Valid
200 OK

### InValid
{
"guardianName": "please metioin legal guardian name(Father/spouse)",
"mobileNumber": " mobile number must contain 10 digitss",
"passoword": "password must contain the folowing\nminimum 8 and atmost 20 characters\natleast one lowercase & one UPPERCASE alphabet\natleast one special character which includes !@#$%&*()-+=^.\natleast one digitdoesn't contain whitespaces",
"email": "please check your email"
}
