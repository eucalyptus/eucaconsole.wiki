# Setup Unit-test Environment

### Install `npm`
Install `npm`, a package manager for JavaScript, if missing.

On `CentOS`, run 

`yum install -y npm`

### Install devDependencies

At the project's home directory `./eucaconsole`, run 

`npm install`

to install npm packages listed in the file `package.json`.

The step above will install `Grunt`, `Karma`, and `PhantomJS` dependencies to construct the JavaScript Unit-test environment on your machine.

---

# Run Unit-test

### Run `karma`

`grunt karma`

The command above will trigger `Jasmine` unit-test and keep the test running in the background. When it detects that any of the JavaScript files listed in `karma.conf.js` has been updated, it will re-trigger the unit-test automatically.**

* **On `vim` editor, you will need to set the option 

`:set backupcopy=yes`

to allow the update of the JavaScript files to be detected. Without this setting, `Karma` thinks the JavaScript file has been deleted on each file edit, which results in refusing to run the section of the unit-test related to the edited file.

### Run `karma:continuous` - Single Run Mode

`grunt karma:continuous`

Unlike the `grunt karma` command, it runs the unit-test only once and exits after. It is also known as `Continuous Integration` mode used by `Travis CI`. 

---

# Jasmine Specs

### Directory and Spec Files

The directory for Jasmine Spec files is located at

`./eucaconsole/static/js/jasmine-spec`

The Jasmine Spec files contains the implementation of the JavaScript unit-test where each Jasmine Spec file is mapped to the Angular module used in this project. For instance, the unit-test

`spec_launchconfig_wizard.js`

maps to the Angular module,

`launchconfig_wizard.js`

### karma.conf.js

In order for `karma` to run the Jasmine Spec files, the Spec, Angular module, and template files must be all listed in the `karma`'s configuration file,

`karma.conf.js`

---

# How to Write Jasmine Unit-test for Angular Module

### Basic Jasmine Unit-test Setup

A simple Jasmine unit-test setup consists of `describe()` and `it()` blocks:  

    describe("<test category>", function() {
        it("<literal description of test>", function() {
            // test procedure comes here
            expect(<value>).MATCHER();
        });
    });

The list of the Jasmine native matchers can be found in [Jasmine 2.0 Documentation](http://jasmine.github.io/2.0/introduction.html)

### `karma.conf.js`

_Angular Module:_

    angular.module('SecurityGroupRules', ['CustomFilters', 'EucaConsoleUtils'])
        .controller('SecurityGroupRulesCtrl', function ($scope, $http, $timeout, eucaUnescapeJson) {
            ... 
            $scope.isRuleNotComplete = true;
            ... 
        }); 

When testing the `SecurityGroupRules` module above, be sure that all the dependencies modules, `('SecurityGroupRules', ['CustomFilters', 'EucaConsoleUtils'])` are listed in `karma.conf.js` file.

If the test requires the template to be loaded as well, then the template also needs to be included on the list, which will be discussed in the below template section.

_karma.conf.js:_

    files: [
        ... 
        'templates/panels/*.pt',
        'static/js/pages/custom_filters.js',
        'static/js/pages/eucaconsole_utils.js',
        'static/js/widgets/securitygroup_rules.js',
        ...
    ]

### Angular Mock

A minimal setup for writing a unit-test for Angular module using Jasmine framework would require setting Angular mock module in `beforeEach()` call as seen below. The function `beforeEach()` will be called before each unit-test function `it()` gets executed.

_Jasmine Unit-test:_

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

### `spyOn()` and `toHaveBeenCalled()`

The function `resetValues()` below contains another function call `cleanupSelections()` within. If you want to write a unit-test to ensure that the function `cleanupSelections()` gets called whenever `resetValues()` is called, `spyOn()` and `toHaveBeenCalled()` pair can be used as below.

_Angular Module:_

    $scope.resetValues = function () {
        ...
        $scope.cleanupSelections();
        $scope.adjustIPProtocolOptions();
    };

_Jasmine Unit-test:_

    describe("Function resetValues() Test", function() {

        it("Should call cleanupSelections() after resetting values", function() {
            spyOn(scope, 'cleanupSelections');
            scope.resetValues();
            expect(scope.cleanupSelections).toHaveBeenCalled();
        });
    });

### `setFixtures()` - Template Loading

The unit-test can be also used to prevent some critical elements on the template from being altered without consideration.

The `beforeEach()` block below shows how to load a template before running the unit-test. The template `securitygroup_rules.pt` will be loaded onto `PhantomJS`'s environment so that a function call such as `$('#inbound-rules-tab')` can be called to grab the static element of the template.

The `template.replace()` lines are needed to disable the template's `<script src=""></script`> and `<link></link>` elements. When a template is loaded onto `PhantomJS`, `PhantomJS` tries to further load other JS or CSS files appeared on those elements, which can be troublesome if their locations are not properly provided in the template -- for instance, some paths to those listed files in the template were specified using dynamic path, in which case `PhantomJS` results in error. Thus, a workaround was to disable such elements on the template and to load the dependencies directly using the karma configuration.

_Jasmine Unit-test:_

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

In some cases, when a function contains calls that interact with some elements on the template, then you will have to load the template that it is expecting in order to allow the function call to be executed without error. The function `cleanupSelections` below contains multiple `jQuery` calls for grabbing select elements.

_Angular Module:_

    $scope.cleanupSelections = function () {
        $timeout( function(){
            if( $('#ip-protocol-select').children('option').first().html() == '' ){
                $('#ip-protocol-select').children('option').first().remove();
            }
            if( $('#groupname-select').children('option').first().html() == '' ){
                $('#groupname-select').children('option').first().remove();
            }
        }, 500);
    };

### `setFixtures()` - Direct HTML Fixtures 

In some situation, the static elements provided by the template will be not satisfy the needed condition for the function. For instance, the function `getInstanceVPCName` below expects the select element `vpc_network` to be populated with options. In real running application condition, the options will be populated by async calls on load. How to mock such AJAX call is described below, however, if your intention is to limit the scope of testing for this specific function only, then you could work around the process of populating the options via AJAX call by directly providing HTML contents that simulate the populated selection element as seen in the `setFixtures()` call below.

_Angular Module:_

     $scope.getInstanceVPCName = function (vpcID) {
         ...
         var vpcOptions = $('#vpc_network').find('option');
         vpcOptions.each(function() {
             if (this.value == vpcID) {
                 $scope.instanceVPCName = this.text;
             }  
         });
     }

_Jasmine Unit-test:_

    beforeEach(function() {
        setFixtures('<select id="vpc_network">\
            <option value="vpc-12345678">VPC-01</option>\
            <option value="vpc-12345679">VPC-02</option>\
            </select>');
    });

    it("Should update instanceVPCName when getInstanceVPCName is called", function() {
        scope.getInstanceVPCName('vpc-12345678');
        expect(scope.instanceVPCName).toEqual('VPC-01');
    });

### Mock HTTP Backend

When writing unit-test for Angular modules, often it is necessary that the backend server to be simulated to allow certain function calls to complete or retrieve needed data. In such cases, Angular's `$httpBackend` module can be used to simulate the response from the backend server.

_Angular Module:_

        $scope.getAllSecurityGroups = function (vpc) {
            var csrf_token = $('#csrf_token').val();
            var data = "csrf_token=" + csrf_token + "&vpc_id=" + vpc;
            $http({
                method:'POST', url:$scope.securityGroupJsonEndpoint, data:data,
                headers: {'Content-Type': 'application/x-www-form-urlencoded'}
            }).success(function(oData) {
                var results = oData ? oData.results : [];
                $scope.securityGroupCollection = results;
            });
            ...
        }

_Jasmine Unit-test:_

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

### Angular `$watch` test

Angular's `$watch()` is frequently used to trigger events when a variable is updated. If you want to create a condition to trigger the `$watch()` setup to react, you could use `$apply()` call to have the update to be detected by Angular module.

_Angular Module:_

    $scope.setWatchers = function () {
        $scope.$watch('securityGroupVPC', function() {
            $scope.getAllSecurityGroups($scope.securityGroupVPC);
        });
    };

_Jasmine Unit-test:_

    it("Should call getAllSecurityGroupVPC when securityGroupVPC is updated", function() {
        spyOn(scope, 'getAllSecurityGroups');
        scope.setWatchers();
        scope.securityGroupVPC = "vpc-12345678";
        scope.$apply();
        expect(scope.getAllSecurityGroups).toHaveBeenCalledWith('vpc-12345678');
    });

### Angular `$on` test 

In some Angular modules, we have `$on()` setup to detect any broadcast signal from other Angular modules. When setting up the unit-test for this setup, you could directly trigger the expecting broadcast signal by using `$broadcast()` call as seen below.

_Angular Module:_

    $scope.setWatchers = function () {
        $scope.$on('updateVPC', function($event, vpc) {
            ...
            $scope.securityGroupVPC = vpc;
        });
    };

_Jasmine Unit-test:_

    it("Should update securityGroupVPC when updateVPC is called", function() {
        scope.setWatchers();
        scope.$broadcast('updateVPC', 'vpc-12345678');
        expect(scope.securityGroupVPC).toEqual('vpc-12345678');
    });

### Angular `$broadcast` test

Paired with `$on()`, you would also want to setup the unit-test for ensuring the condition for the corresponding broadcast signal is made. If you want to check if the `$broadcast()` call is triggered correctly, you could use `spyOn()` and `toHaveBeenCalledWith()` setup on the `$broadcast()` call with the proper signal signatures as seen below.

_Angular Module:_

    $scope.setWatcher = function () {
        $scope.$watch('securityGroupVPC', function () {
            $scope.$broadcast('updateVPC', $scope.securityGroupVPC);
        });
    };

_Jasmine Unit-test:_

    it("Should broadcast updateVPC when securityGroupVPC is updated", function() {
        spyOn(scope, '$broadcast');
        scope.setWatcher();
        scope.securityGroupVPC = 'vpc-12345678';
        scope.$apply();
        expect(scope.$broadcast).toHaveBeenCalledWith('updateVPC', scope.securityGroupVPC);
    });