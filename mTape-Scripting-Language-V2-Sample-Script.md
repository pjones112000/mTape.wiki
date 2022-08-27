     #!mtape2

     # Built-in variables:
     # $0 = Current volume number
     # $1 = Reason for calling the script (New Tape,Archive Started,Archive Ended,Alert)
     # $2 = New volume number
     # $3 = Message From mTape

     # Methods may accept parameters...parameters must be enclosed in the parenthesis
     # multiple parameters must be separated by a comma.
     # The parameter listed in the method definition will be used as the variable name.
     # Currently all variables are global and can only be defined once.
     # You cannot repeatedly call a method that has parameters nor one that defines/sets variables.
     # This scripting language was not intended to be a full automation language nor particularly rich.
     # It's purpose was mainly for automation of the tape change mechanism and sending emails.
     # At some later time, I intend to add functionality to support automatic tape change mechanisms.

     # note that this method's name is sendemail not sendmail....sendmail is a built-in method for actually sending the email.
     # This method accepts 2 parameters, the subject line and the message for the email.
     # Message can include carriage returns in the form of \r\n
     # Pasword is in cleartext at the moment.  I will be adding encryption later
     # Sendmail currently requires an SSL enabled SMTP server.

     sendemail("SUBJECT","MESSAGE"){
        # Required variables for the SendMail function
        MailSender="mail sender email address"
        MailRecipient="recipient email address"
        MailUser="SMTP user"
        MailPassword="SMTP password"
        MailHost="SMTP server"
        MailPort="587"
        MailSubject="$SUBJECT"
        MailMessage="$MESSAGE"
        SendMail()
     }

     # Called when there is a new tape required.  This example is intended for interactive execution.
     newtape(){
	     # This command attempts to eject the tape from the drive in preparation for a new volume.
	     EJECT()
    
	     sendemail("[mTape] New Tape Required","The end of tape was detected.  Please insert tape volume $VOLUME into the drive")

	     # Print the message to the screen
	     Print "New tape required"
	     Print "Please insert volume $VOLUME"
	     Print "Press any key to continue"
	     Print "WARNING: The new tape WILL be erased"

	     # Waiting for keypress is useful when interaction is ideal
	     # Wait for a keypress or continue if new tape detected.
	     KEYPRESS()
     }

     # This will send an email indicating that the backup has begun.
     startbackup(){
         sendemail("[mTape] Archiving has begun","Tape archiving has begun starting on $0 at $DATETIME")
     }

     # This will notify that the backup has completed.
     endbackup(){
         sendemail("[mTape] Archiving has completed","Tape archive completed on $0 at $DATETIME")
     }

     # Alerts the user.....not currently used, but, looking for a use case.
     alert(){
        sendemail("[mTape] Archiving alert","Tape archive sent an alert at $DATETIME.  $3")
     }

     # Alerts the user that a specific tape volume is required.
     loadtape(){
	    # This command attempts to eject the tape from the drive in preparation for a new volume.
	    EJECT()
    
	    sendemail("[mTape] Specified Tape Volume Required","Please insert tape volume $0 into the tape drive")
     }

     # Below are either general comments and documentation or examples of some additional capabilities not used above.
     # Sendmail + DetectNewTape are useful when running in batch mode
     # Instead of the above, you can also just wait for a new tape to be inserted....less safe, but, makes backup easier.
     #DetectNewTape()

     # Calls an external script or executable.  If return code is anything other than zero, execution will abort
     #CALL "C:\TEMP\TEST.BAT $VOLUME $REASON"


     # Future development ideas
     # If Then Else
     # Do While loops
     # Code blocks for case statements
     # Note, that anything not included in a defined method is technically in method "main"
     # and technically could be recursively called.

     # Case statement is checking the reason code (i.e. $1)
     # Then calling the specified method if there is a match.
     # Case statements must follow this format and can only currrently include one method.
     # Select(whatever is being compared against)
     # case expected value:  (colon is required as terminator)
     # Method to call....method cannot currently tape parameters
     # end select to finalize the case statement.  There is no default case at the moment.

     select($1)
     case New Tape: 
        newtape()
     case Archive Started:
        startbackup()
     case Archive Ended:
        endbackup()
     case Alert:
        alert()	
     case Tape Needed:
        loadtape()
     end select
