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

    describe("Function resetValues() Test", function() {

        it("Should call cleanupSelections() after resetting values", function() {
            spyOn(scope, 'cleanupSelections');
            scope.resetValues();
            expect(scope.cleanupSelections).toHaveBeenCalled();
        });
    });

### setFixtures() - Template Loading

    beforeEach(function() {
        var template = window.__html__['templates/panels/securitygroup_rules.pt'];
        // remove <script src> and <link> tags to avoid phantomJS error
        template = template.replace(/script src/g, "script ignore_src"); 
        template = template.replace(/\<link/g, "\<ignore_link"); 
        setFixtures(template);
    });

    describe("Template Label Test", function() {

        it("Should #inbound-rules-tab link be labeled 'Inbound'", function() {
            expect($('#inbound-rules-tab').text()).toEqual('Inbound');
        });
    });

### setFixtures() - Direct HTML 

    beforeEach(function() {
        setFixtures('<select id="vpc_network">\
            <option value="vpc-12345678">VPC-01</option>\
            <option value="vpc-12345679">VPC-02</option>\
            </select>');
    });

### Mock HTTP Backend

    describe("Function getAllSecurityGroups Test", function() {

        var vpc = 'vpc-12345678';

        beforeEach(function() {
            setFixtures('<input id="csrf_token" name="csrf_token" type="hidden" value="2a06f17d6872143ed806a695caa5e5701a127ade">');
            scope.jsonEndpoint  = "securitygroup_json";
            var data = 'csrf_token=2a06f17d6872143ed806a695caa5e5701a127ade&vpc_id=' + vpc 
            httpBackend.expect('POST', scope.jsonEndpoint, data)
                .respond(200, {
                    "success": true,
                    "results": ["SSH", "HTTP", "HTTPS"]
                });
        });

        afterEach(function() {
            httpBackend.verifyNoOutstandingExpectation();
            httpBackend.verifyNoOutstandingRequest();
        });

        it("Should have securityGroupCollection[] initialized after getAllSecurityGroups() is successful", function() {
            scope.securityGroupJsonEndpoint = "securitygroup_json";
            scope.getAllSecurityGroups(vpc);
            httpBackend.flush();
            expect(scope.securityGroupCollection[0]).toEqual('SSH');
            expect(scope.securityGroupCollection[1]).toEqual('HTTP');
            expect(scope.securityGroupCollection[2]).toEqual('HTTPS');
        });
    });

### Angular $watch test

        it("Should call getAllSecurityGroupVPC when securityGroupVPC is updated", function() {
            spyOn(scope, 'getAllSecurityGroups');
            scope.setWatchers();
            scope.securityGroupVPC = "vpc-12345678";
            scope.$apply();
            expect(scope.getAllSecurityGroups).toHaveBeenCalledWith('vpc-12345678');
        });

### Angular $on test 

        it("Shouldn't update securityGroupVPC when updateVPC is called and vpc value is undefined", function() {
            scope.setWatchers();
            scope.$broadcast('updateVPC', undefined);
            expect(scope.securityGroupVPC).toEqual('None');
        });

### Angualr $broadcast test

        it("Should broadcast updateVPC when securityGroupVPC is updated", function() {
            spyOn(scope, '$broadcast');
            scope.securityGroupJsonEndpoint = "securitygroup_json";
            scope.instanceVPC = vpc;
            scope.setWatcher();
            scope.securityGroupVPC = vpc;
            scope.$apply();
            expect(scope.$broadcast).toHaveBeenCalledWith('updateVPC', scope.securityGroupVPC);
        });

