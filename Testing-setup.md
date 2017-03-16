## Karma/Jasmine
SWAN uses [Karma](https://karma-runner.github.io/1.0/index.html) and [Jasmine](https://jasmine.github.io/) for testing. To setup the frameworks (on Ubuntu 16.04), follow these steps:

1. Install [npm](https://www.npmjs.com/): `sudo apt install npm`
2. Open a terminal and navigate to `<your-SWAN-folder>/src/main/webapp/`. Then, enter the following commands:  
`npm install karma --save-dev`  
`npm install karma-jasmine karma-chrome-launcher jasmine-core --save-dev`

3. You should then be able to run the unit tests by simply typing `karma start`. Note that you have to be in the aforementioned folder to do this.