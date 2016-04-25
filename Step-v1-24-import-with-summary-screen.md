## 24 Import with summary screen

### 24.1 Description

The previous step of this tutorial describes an import process that updates the database without feedback to the user about which records have been updated. In some cases you might want to have more control on this process, ranging from just displaying a summary of the updated records to an explicit acknowledgment for each intended change.

This step describes the simple case of displaying a page listing the changed records after the update. It is just an example for adding user validation to import functions.

### 24.2 The changes

#### 24.2.1 Files:
* README.md
* helloworld.xml

Again, these files have been updated to reflect version info.

#### 24.2.2 admin/views/helloworlds/view.html.php

A button is added for selecting checked import.

#### 24.2.3 admin/views/helloimport

The button displays a separate view page for handling the import. The page contains a button to select the import file to upload. Execute the import by clicking the  _'Upload'_  button, or cancel by clicking _'Go Back'._

#### 24.2.4 admin/views/helloimport/tmpl/default.php

This layout contains the form with those buttons. The  _'Upload'_  button submits the form and posts the import data to the server.

#### 24.2.5 admin/views/helloimport/view.html.php

The view starts the layout template of the previous section, and also catches the posted data after clicking the  _'Upload'_  button.

When posted data is received, it is imported into the database using the  _import_csv()_  and  _import_xls()_  methods, just like the controller did in the previous step 23.2.4 of this tutorial. In this step, however, these functions also create a table with the imported data which is then displayed in the current view.

### 24.3 Source files for this step
* [Download Joomla-Hello-Front-End v1-24](https://github.com/Hy-Fly/Joomla-Hello-Front-End/archive/v1-24.zip)
* [View Joomla-Hello-Front-End v1-24](https://github.com/Hy-Fly/Joomla-Hello-Front-End/commit/5a38bc67c0ee7f0c14fdd159699f8bd7965bf43d)


### 24.4 Testing the features of this step
1. Perform the same test as in the previous section 23.4 of this tutorial.
2. Verify that the table lists the changes from the uploaded import file.
