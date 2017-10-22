# Folder Structure
ASP.NET MVC uses a very specific folder structures, using "Feature folders" which forces organization of each element.

`/WebApp/WebApp` contains the entire project. From here, you'll see a few configuration json files, `wwwroot` which contains all public JS and CSS files (including Bower dependencies) and Startup classes. All folders described below are within /WebApp/WebApp:

* **/Controllers** contains the single controller for the landing and registration page views.
* **/Views** contains the landing page and registration page views (html files).
* **/Models** contains C# classes that represent each table in the database.
* **/Infrastructure** contains some code to make the feature folders work properly.
* **/Features** contains both the `Student` and `Admin` areas of the application. We are currently only developing the `Student` sub-folder.
* **/Features/Student** contains folders for each "section" of the website. This includes the Dashboard, Enrollment & My Courses sections. Within each sub-folder you'll see a single `[FolderName]Controller.cs` file which contains all the related application logic, and then one or more views (`*.cshtml` files) which the Controller file returns to. All of the methods within a .cs controller class are commented to describe their function.
* **/Features/Student/Shared** contains the shared layout html file which all the views in `Student` use.

