Deploying with Travis CI means any updates to the `master` branch to be automatically deployed. Three files will be required: `.travis.yml`, `deploy_static.pem.enc`, and `deploy.sh`. [Refer to victory-docs for an example](https://github.com/FormidableLabs/victory-docs).

## Instructions

1. Make sure the static build is successful by testing it locally:
  ```sh
  builder run build-static # Builds site to static HTML/JS in `/build`

  builder concurrent server-static open-static # Open the static build in your browser
  ```

2. Flip the switch on for your new repo here: https://travis-ci.org/profile/FormidableLabs

3. Assuming you have the SSH keys to access the server, they need to be stripped of their password and converted to `.pem` format. This can be done in one step in the terminal: 

  ```sh
  openssl rsa -in ./PATH_TO_KEY/id_rsa -out deploy_static.pem
  ```

4. In order to securely access the server without storing the keys publicly, [encrypt the key with the travis gem](https://docs.travis-ci.com/user/encrypting-files/). This will generate encrypted environment variables that are stored on travis, and which only travis can use to access the server. Note: encrypted environment variables are not available for pull requests from forks.

  ```
  gem install travis
  travis encrypt-file ~/PATH_TO_KEY/deploy_static.pem
  ```

  Follow the instructions from the gem. You’ll copy/paste a line to the `before_install:` of the `.travis.yml` file that will look something like this: 

  ```
  # Decrypt the key file
    - openssl aes-256-cbc -K $encrypted_var_key -iv $encrypted_var_iv -in deploy_static.pem.enc -out deploy_static.pem -d
  ```

  Make sure this line does not preserve any of the filepath to the key, e.g. if it says `./deploy_static.pem`, remove `./`.

5. Make sure `deploy.sh` is executable for Travis: `chmod a+x deploy.sh`

6. Delete `deploy_static.pem`. **Do not commit `deploy_static.pem`, the secret key to our beautiful website!**

7. Commit `deploy_static.pem.enc`, `.travis.yml`, and `deploy.sh`. 
