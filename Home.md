# Deploying Leech-Pro on Heroku with Github Workflows

## Pre - Requirements
 - A GitHub Account
 - Heroku Account.
 - Some Patience

## Deployment
 1.  Give a star and Fork this repo . 

 2.  Go to `Repository Settings -> Secrets`

  ![secrets](https://telegra.ph/file/bb8cb0eced5caad68a41b.jpg)

3. Add the below Required Variables one by one by clicking `New Repository Secret` everytime.
* `HEROKU_EMAIL` Heroku Account Email Id in which the above app will be deployed
* `HEROKU_API_KEY` Your Heroku API key, get it from https://dashboard.heroku.com/account
* `HEROKU_APP_NAME` Your Heroku app name, Name Must be unique
* `CONFIG_FILE_URL` Fill [This](https://github.com/MaxxRider/Leech-Pro/raw/master/sample_config.env) using any text editor.

     ![STEP 1 2 3](https://telegra.ph/file/18b88281fed8ea725843d.jpg)
     ![STEP 4](https://telegra.ph/file/af4c4babd50a5ef6c6e05.jpg)
     ![STEP 5](https://telegra.ph/file/03d1cf7d12f7b96d69a0b.jpg)

* **NOTE**: Remove commit id from raw link to be able to change variables without updating the `CONFIG_FILE_URL` in secrets. should be in this form: 
```
https://gist.githubusercontent.com/username/gist-id/raw/config.env
```
* You only need to restart your bot after editing `config.env` gist secret.

4. After adding all the above Required Variables go to Github Actions tab in your repo

5. Select `Manually Deploy to Heroku` workflow as shown below:

     ![Example Deploy To Heroku](https://telegra.ph/file/8c713c4af03d22248d9a6.png)

6. Then click on Run workflow

     ![Run workflow](https://telegra.ph/file/4de8e83f8640995bc90e3.png)

7. Done! your bot will be deployed now.


## NOTE 
  * Recommended to use 1 App in 1 Heroku account and Don't use bin/fake credits card, because your Heroku account will get banned.
  * Don't change/edit variables from Heroku if you want to change/edit do it in config.env from your gist.

## CREDITS
  * [`Slam Team`](https://github.com/SlamDevs) For Giving An Example To Make GitHub Work Flows & Wiki 