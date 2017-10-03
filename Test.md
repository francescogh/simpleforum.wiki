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
4) **Login system**
I used and rapidly configured the one provided by Yii
5) **Voting system**
I used jQuery and Ajax in order to do that. I reused the same sub-view for both the thread view and the post view.
I'd make it a widget in order to make it more easily reusable, and put the static resources in an asset bundle. So far I took PHP code and Javascript code separate.
6) **Thread view counters**
Done. I used cookies; however I didn't have time to deal with the scenario with disabled cookies at best.
7) **Spam prevention to forms**
If I've had time, I'd develop
    * a no captcha recaptcha validation
    * a feature to unallow the user to write more that 1 message every {aShortTime} and more than {N} messages each day.

Further considerations:
* I'm aware that the code is not everywhere well commented.
