Guitester framework follows the Page Object Model (POM). Under this model, for each web page in the application there should be a corresponding page class. 

* For each resource type its page classes should be placed in a directory named "resource_type" in  /tests/selenium/guiops/pages. 

`Example: instancedetail.py contains the class for the instance detail page and instance_lp.py contains the class for the instance landing page. These files are located in tests/selenium/guiops/pages/instance directory.`

* Each modal dialog should have its own class in tests/selenium/guiops/dialogs/resource_type_dialogs.py for each resource_type.

`Example: CreateSnapshotModal, DeleteSnapshotModal, RegisterSnapshotAsImageModal are classes in tests/selenium/guiops/dialogs/snapshot_dialogs.py`

 
* Each page object must contain only operations that can be performed on that page. 

* Operations on each page are performed using selenium api methods located in tests/selenium/guiops/selenium_api/selenium_api.py that are in the core of Guitester framework.  

* Each service type 


