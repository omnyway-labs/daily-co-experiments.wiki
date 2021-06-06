**Work in Progress: Not Complete**

```
npm install -g @aws-amplify/cli
amplify init
amplify init
Note: It is recommended to run this command from the root of your app directory
? Enter a name for the project dailycoexperiments
The following configuration will be applied:

Project information
| Name: dailycoexperiments
| Environment: dev
| Default editor: Visual Studio Code
| App type: javascript
| Javascript framework: react
| Source Directory Path: src
| Distribution Directory Path: build
| Build Command: npm run-script build
| Start Command: npm run-script start

? Initialize the project with the above configuration? No
? Enter a name for the environment dev
? Choose your default editor: Emacs (via Terminal, Mac OS only)
? Choose the type of app that you're building javascript
Please tell us about your project
? What javascript framework are you using react
? Source Directory Path:  src
? Distribution Directory Path: dist
? Build Command:  yarn build
? Start Command: yarn start
Using default provider  awscloudformation
? Select the authentication method you want to use: AWS profile

For more information on AWS Profiles, see:
https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-profiles.html

? Please choose the profile you want to use qa
Profile qa is configured to assume role
  arn:aws:iam::842144230623:role/CrossAccountAdmin
It requires MFA authentication. The MFA device is
  arn:aws:iam::757605369298:mfa/rberger
? Enter the MFA token code: 633566

... Cloudformation stuff

✔ Successfully created initial AWS cloud resources for deployments.
✔ Initialized provider successfully.
Initialized your environment successfully.

Your project has been successfully initialized and connected to the cloud!

Some next steps:
"amplify status" will show you what you've added already and if it's locally configured or deployed
"amplify add <category>" will allow you to add features like user login or a backend API
"amplify push" will build all your local backend resources and provision it in the cloud
"amplify console" to open the Amplify Console and view your project status
"amplify publish" will build all your local backend and frontend resources (if you have hosting category added) and provision it in the cloud

Pro tip:
Try "amplify add api" to create a backend API and then "amplify publish" to deploy everything

```

* Install the Amplify Node modules we’ll be using for Authentication
```shell
yarn install aws-amplify aws-amplify-react
```

* Copy the css for the amplify UI widgets into the proper resource for our app’s
  css to be picked up
    * Note: I was looking for a better way to do this that is more via
      configuration. If anyone knows a better way please let me know

``` shell
cp node_modules/@aws-amplify/ui/dist/style.css resources/public/css/aws-amplify-ui-style.css
```
* Update `resources/public/index.html` to incorporate that css by adding the following line in the `<head>` section
``` html
<link href="css/aws-amplify-ui-style.css" rel="stylesheet" type="text/css">
```
