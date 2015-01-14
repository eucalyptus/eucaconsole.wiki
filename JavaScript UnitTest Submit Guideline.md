## Setup

### Install npm
Install `npm`, a package manager for JavaScript, if missing.

On `CentOS`, run 

`yum install -y npm`

### Install devDependencies

At the project's home directory `./eucaconsole`, run 

`npm install`

to install npm packages listed in the file `package.json`.

The step above will install `Grunt`, `Karma`, and `PhantomJS` dependencies to construct the JavaScript Unit-test environment on your machine.

---

## Run Unit-test

### Run Karma

`grunt karma`

The command above will trigger `Jasmine` unit-test and keep the test running in the background. When it detects that any of the JavaScript files listed in `karma.conf.js` has been updated, it will re-trigger the unit-test automatically.**

* **On `vim` editor, you will need to set the option 

`:set backupcopy=yes`

to allow the update of the JavaScript files to be detected. Without this setting, `Karma` thinks the JavaScript file has been deleted on each file edit, which results in refusing to run the section of the unit-test related to the edited file.

### Run Karma in Single Run Mode

`grunt karma:continuous`

Unlike the `grunt karma` command, it runs the unit-test only once and exits after. It is also known as `Continuous Integration` mode used by `Travis CI`. 

---

## Jasmine Spec Files

### Directory 

The directory for Jasmine Spec files is located at

`./eucaconsole/static/js/jasmine-spec`

The Jasmine Spec files contains the implementation of the JavaScript unit-test where each Jasmine Spec file is mapped to the Angular module used in this project, for instance, the unit-test

`spec_launchconfig_wizard.js`

maps to the Angular module,

`launchconfig_wizard.js`

### karma.conf.js

In order for `Karma` to run the Jasmine Spec files, the Spec, Angular module, and template files must be all listed in the Karma's configuration file,

`karma.conf.js`

---

## How to Write Jasmine Unit-test for Angular Module

### Basic Test Setup with Angular Mock

    describe("SecurityGroupRules", function() {

        beforeEach(angular.mock.module('SecurityGroupRules'));
        var scope, httpBackend, ctrl;
        // Inject the $controller and $rootScope services in the beforeEach block
        beforeEach(angular.mock.inject(function($rootScope, $httpBackend, $controller) {
            scope = $rootScope.$new();
            httpBackend = $httpBackend;
            ctrl = $controller('SecurityGroupRulesCtrl', {
                $scope: scope
            });
        }));

        describe("Initial Values Test", function() {
            it("Initial value of isRuleNotComplete is true", function() {
               expect(scope.isRuleNotComplete).toBeTruthy();
            });
        });
    });



### SpyOn and toHaveBeenCalled()

### Angular Mock

### setFixtures() - Template Loading

### Angular $watch test

### Angular $broadcast test 
