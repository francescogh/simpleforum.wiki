SimpleForum is a Yii2 application.

In order to install the application:
* install the repository on your preferred host
* run composer update to install all git ignored files
* create an empty database
* configure yii (config/db.php)
* run yii migrate

About the test tasks:
1) **Database design and implementation**
Done.
2) **Add forms that allow users to add new Threads and Posts**
Done.
3) **Validation**
    * I allowed content to have maximum of 100 characters.
    * I disallowed URLs to be used in it (In order to do that, I took the regex from Yii's URLvalidator code and changed it a bit).
    * At the end I didn't really understood what did you mean about "... block posts with content as below ...". I developed a standalone validator that checks for some bad patterns to unallow. I'd upgrade it making it to take those patterns form the db, where to put other patterns as soon as they are recognized by the forum adminstrators.

