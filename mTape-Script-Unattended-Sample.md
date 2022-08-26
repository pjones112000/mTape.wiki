Sample mTape script for unattended/batch use.
Click [[here|mTape Script Interactive Sample]] for the attended script sample.

     #!mtape

     # This command attempts to eject the tape from the drive in preparation for a new volume.
     EJECT()

     # Required variables for the SendMail function
     MailSender="sender@mailserver.com"
     MailRecipient="recipient@mailserver.com"
     MailUser="mailserveruser"
     MailPassword="mailserverpassword"
     MailHost="mailserver"
     MailPort="587"
     MailSubject="[mTape] New Tape Required"
     MailMessage="The end of tape was detected.  Please insert tape volume $VOLUME into the drive"
     SendMail()

     # Wait for a tape to be inserted into drive
     DetectNewTape()
