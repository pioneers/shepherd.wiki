Sometimes you want to run the Travis build using a secret file, but you do not want to add the file to the repo. The solution is to encrypt it. Travis file-encrypt uses RSA 256 for some nice public encryption, and here is a guide on how to use it!

This guide was written for Linux, **this will not work on windows, it is a known issue with Travis**.

This guide is specifically for creating the google sheets authentication token. You will need to adapt it to other circumstances.

1. install ruby `sudo apt-get ruby`

2. install travis `gem install travis`

3. make a new github auth key, or use one you already have.

4. run `travis login --pro -X --github-token <auth_token_here>`

5. don't worry if it says you aren't logged in

6. run `travis encrypt-file --pro sheets/user_token.json --add`

7. open .travis.yml and change the path to the encrypted token to `/shepherd/sheets/user_token.json.enc` and the path to create the token to `/shepherd/sheets/user_token.json`

8. move the encrypted token inside sheets `mv user_token.json.enc sheets`