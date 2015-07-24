Guitester framework follows the Page Object Model (POM). Under this model, for each web page in the application there should be a corresponding page class. 

* For each resource type its page classes should be placed in a directory named "resource_type" in  /tests/selenium/guiops/pages. 

`Example: instancedetail.py contains the class for the instance detail page and instance_lp.py contains the class for the instance landing page. These files are located in tests/selenium/guiops/pages/instance directory.`

* Each page object must contain only operations that can be performed on this page. 

The basic selenium api methods used in Guitester are located in tests/selenium/guiops/selenium_api/selenium_api.py
