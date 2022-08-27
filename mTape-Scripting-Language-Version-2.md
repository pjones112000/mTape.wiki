The mTape scripting language v2.0 is a simplistic scripting language used my mTape to allow for user defined actions when a new tape or specific tape volume is required.

The file extension is irrelevant; however, the file MUST begin with #!mtape2 to be recognized as an mTape2 script.

**NOTE:** This is documenting mTape Scripting Language version 2.0, the previous version documentation can be accessed [[here|mTape Scripting Language]].

Comments are prefixed with the # character and must be the first character of the line...no in-line comments are currently allowed.

      BUILT-IN MEHODS:
      KEYPRESS()       - Wait for the user to press any key.

      The three methods below are particularly useful in an unattended/batch execution.
      EJECT()          - Ejects the tape from the tape drive.
      DetectNewTape()  - Loops until a tape has been inserted. 
      SendMail()       - Sends an SMTP email (described below).

      USER-DEFINED METHODS:
      User-defined methods are constructed by starting a line with the method name followed by an open parenthesis, one or more parameter names (each 
      enclosed in double quotes) separated by commas with a close parenthesis and an open curly brace,  example:
      userDefinedMethod("Parameter1","Parameter2"){
      
      One or more methods or statements can be typed on the following line(s) with a closed curly brace as the only character on the last line of the 
      method.  Example:

      userDefinedMethod("Parameter1","Parameter2"){
           Method1();
           Statement 1
           ...
      }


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

      VARIABLE USAGE:
      Variables, including parameters, are accessible by their name preceded by a dollar sign (i.e. $).  Example:
      $VOLUME

      There are several built-in variables:
      $Volume            - The requested volume
      $REASON            - The reason the script is being executed (New Tape, Archive Started, Archived Ended, Tape Needed, or Alert.
      $0                 - Current tape volume
      $1                 - Reason (same as $REASON)
      $2                 - New volume requested
      $3                 - Message from mTape (if available)
      $DATETIME          - The current date and time.


      CONDITIONALS:
      SELECT...CASE...END CASE
                         - This conditional will determine if the value of the SELECT matches one or more CASE statements, and if so execute a method or 
                           statement, with END CASE ending the SELECT.  Example:
                           
                           # Determine which method to run depending on the reason the script is being called.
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

                           Note that there currently can be only a single method or statement following the case statements.  Case statement code blocks
                           are on the roadmap.


      FUTURE DEVELOPMENT:
      If...Then...Else structures
      Do...While loops
      For loops

A Sample script for mTape Scripting Language Version 2.0 can be found [[here|mTape Scripting Language V2 Sample Script]]