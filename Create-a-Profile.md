# Create a Profile

## Overview

Public users of the app can create an account to create facts and edit facts they've created.

## Functionality

### API - [Random User](https://randomuser.me)
When the user creates their profile, it will make an API call to get a random set of user information.

`https://randomuser.me/api/?format=JSON&nat=us&noinfo&results=1`
1. `format` is set to JSON data format.
2. `nat` is set to United States so all users are 'us citizens'
3. `noinfo` included so only the data is returned and seed, results, page, and version data is not returned
4. `results` is set to one so only one person is returned
