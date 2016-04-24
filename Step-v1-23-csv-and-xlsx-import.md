## 23 csv and xlsx import

### 23.1 Description

If your Joomla application requires updates with a substantial amount of data, it may be more convenient to have the user collect the data offline and upload it in a file than to require the data to be entered interactively. Fortunately, it is quite easy to upload files using html and php facilities, but it does require carefully designed code to avoid upload problems or security issues. See for instance [w3schools.com](http://www.w3schools.com/php/php_file_upload.asp) or [php.net](http://php.net/manual/en/features.file-upload.post-method.php) .

File upload is based on an html form that includes an  _&lt;input type=”file”&gt;_  tag. This  _&lt;input&gt;_  tag is displayed as a button, which pops up a file selection dialog when clicked. The data from the file will be posted to the server when the form is submitted, much like data that a user has entered by filling in an  _&lt;input type="text"&gt;_  text field.

The upload functionality is implemented by means of the following classes:
* first, an upload button is defined that is attached to a form with the  _&lt;input type=”file”&gt;_  tag. When this button is clicked, a file selection dialog is displayed and the user can submit the file for upload.The button is defined in _'admin/button/importfile.php' ._
* The uploaded file is received as post data by controller _'admin/controllers/helloimport.php' ._
* The data is stored in the database by model class _'admin/models/helloimport.php' ._


### 23.2 The changes

#### 23.2.1 Files:
* README.md
* helloworld.xml

Again, these files have been updated to reflect version info.

#### 23.2.2 admin/button/importfile.php

This file defines a button class of type  _'importFile'_  which inserts a form with the  _&lt;input type=”file”&gt;_  button in the view presented to the user.

#### 23.2.3 admin/views/helloworlds/view.html.php

This view is updated to include the above button.

#### 23.2.4 admin/controllers/helloimport.php

This controller receives the uploaded data. It has two main entrypoints:  _importcsv()_  for processing an uploaded csv file, and  _importxls()_  for an uploaded Excel file. The Excel data is read using the  _PHPexcel_  package, as described in the export chapters 22 of this tutorial.

#### 23.2.5 admin/models/helloimport.php

The database is updated with this model class. For simplicity of this tutorial, only the fields  _'id', 'uid'_  and  _'greeting'_  are imported.

### 23.3 Source files for this step
* [Download Joomla-Hello-Front-End v1-23](https://github.com/Hy-Fly/Joomla-Hello-Front-End/archive/v1-23.zip)
* [View Joomla-Hello-Front-End v1-23](https://github.com/Hy-Fly/Joomla-Hello-Front-End/commit/c84f0dc262a3fec2cc3455972ba510f61a4fc2a9)


### 23.4 Testing the features of this step
1. Create a csv or Excel file to import. You can use a previously exported file and adapt that, or you can create a new file from scratch.
1. Log in either the backend or the frontend as a user with upload permission.
1. Upload the file by clicking  _'Import csv'_  for a csv import file, or  _'Import xls'_  for an Excel file.
1. Check the import by inspecting the item list overview page, and/or the item edit page.
