Example requiring interaction
Click [[here|mTape Script Unattended Sample]] to see the unattended script example.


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

     # Print the message to the screen
     Print "New tape required"
     Print "Please insert volume $VOLUME"
     Print "Press any key to continue"
     Print "WARNING: The new tape WILL be erased"

     # Waiting for keypress is useful when interaction is ideal
     # Wait for a keypress or continue if new tape detected.
     KEYPRESS()
