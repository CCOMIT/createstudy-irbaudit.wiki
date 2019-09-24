Jimmy presented the random output and walked through the code. 

Takeaways:

* The website really is only for our purposes, as we will be emailing the randomized output
* Emails will go out quarterly.  We can generate by hand for the time being.
* Jimmy gave me the db info and said Lucas can get me access
* Chris brought up that some auth/auth should be implemented so Jimmy will handle that
* Chris wants me to use log4net for auditing.  I think just the MRNs need to be logged.  He mentioned that most of the work should be done by configuring log4net rather than calling it from code.

Possible future enhancements:
* Provide means for end users to record their audit results
* Report that shows instances where there is a big disparity between recorded and actual enrollment dates