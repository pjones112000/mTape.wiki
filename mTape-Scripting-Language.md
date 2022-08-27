The mTape scripting language is a simplistic scripting language used my mTape to allow for user defined actions when a new tape or specific tape volume is required.

The file extension is irrelevant; however, the file MUST begin with #!mtape to be recognized as an mTape script.

**NOTE:** This is documenting mTape Scripting Language version 1.0, I have since developed mTape Scripting Language version 2.0...which is documented [[here|mTape Scripting Language Version 2]].

Comments are prefixed with the # character and must be the first character of the line...no in-line comments are currently allowed.

     MEHODS:
     KEYPRESS()       - Wait for the user to press any key.

     The three methods below are particularly useful in an unattended/batch execution.
     EJECT()          - Ejects the tape from the tape drive.
     DetectNewTape()  - Loops until a tape has been inserted. 
     SendMail()       - Sends an SMTP email (described below).

     STATEMENTS:
     Print            - Prints the following quoted text to standard output.
     Call             - Executes the following quoted text as a command shell and waits for it's exit.
                        Call is untested at the moment, but, should work as it's just calling the same
                        code that calls a DOS batch file.
 
     VARIABLES:
     Variables must be in the format of:
     VariableName="Variable Value"

     SENDMAIL METHOD:
     SendmMail will send an SMTP email; however, to do so there are 8 variables that must be defined:
     MailSender       - This must be a valid email address of who is sending the email... note that some
                        mail hosts require that it be a registered email account.
     MailRecipient    - A valid email address of who will receive the email.
     MailUser         - User account for the mail host.
     MailPassword     - An (currently) unencrypted password for the above mail user.
     MailHost         - SMTP host server
     MailPort         - SMTP port on the above mail host
     MailSubject      - Subject line for the email to be sent.
     MailMessage      - The message to be sent.  There are two optional replaceable values in the email message:
                        $VOLUME this will be replaced with the volume that needs to be inserted.
                        $REASON either NewTape...meaning that a new tape is required, or Needed...meaning that
                        this is the tape that is being requested.
     Once all of the above variables have been defined, when SendMail() is reached, an email will attempt to be
     sent.  SendMail() is particularly useful in unattended or batch execution.

     FUTURE DEVELOPMENT:
     If...Then...Else structures
     Do...While loops
     For loops
     Code blocks

[[Sample Script|mTape Script Interactive Sample]]
