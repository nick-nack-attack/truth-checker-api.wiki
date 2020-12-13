# Create a Profile

## Overview

Public users of the app can create an account to create facts and edit facts they've created.

## Functionality

### API - [Random User](https://randomuser.me)
Link to documentation: https://randomuser.me/documentation
When the user creates their profile, it will make an API call to get a random set of user information.

`https://randomuser.me/api/?format=JSON&exc=registered,cell&nat=us&noinfo&results=1`
* `format` is set to JSON data format.
* `exc` will exclude registered and cell fields
* `nat` is set to United States so all users are 'us citizens'
* `noinfo` included so only the data is returned and seed, results, page, and version data is not returned
* `results` is set to one so only one person is returned

### Fake user data 
This is stored in database as the following:

1. Gender : `results[0].gender`

2. Full name : `results[0].name.first` + `results[0].name.last`

3. Address : `results[0].location.street` + `results[0].location.city ` + `results[0].location.state` + `results[0].location.postcode`

4. GPS coordinates : `results[0].latitude` + `results[0].longitude`

5. UUID : `results[0].login.uuid`

6. Inbox : `results[0].email`

7. Date of Birth : `results[0].dob.date`

8. Phone : `results[0].phone`

9. SSN : `results[0].id.value`

10. Photo : `results[0].picture.large`

